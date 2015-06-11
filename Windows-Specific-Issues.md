# Windows Status

Windows server creation is more complex than linux due to windows image defaults (winrm, firewall) that need workarounds and APIs that are intended to [updating instance settings](https://github.com/vulk/knife-vcair/blob/develop/lib/chef/knife/vcair_server_create.rb#L166-169) (password setting, expiration, and forced change via rdp). Due to this complexity integrating workarounds specific to windows are more time consuming than linux images. It would be beneficial to look at fixing the API's and base images before implementing workarounds.


## Instance / Image Defaults that are troublesome:

* _Issue:_ Winrm isn't enabled by default

_Workaround:_ ```--customization-sript``` with winrm config and firewall opening, requires two boots 

* _Issue:_ Internal DNS doesn't resolve internet addresses even when assigned network is internet routable

_Workaround:_ ```--customization-script`` w/ ```netsh interface ipv4 add dnsserver```

* _Issue:_ Password is required to be changed manually via the rdesktop console

_Workaround:_ ```--customization-script``` to set password not expire and another to set the password manually, requires two boots


## API requests that do not function:

* _Issues:_ Setting passwords, Requesting non-expiration of password, and Auto-generation of password

_Workaround:_ ```--winrm-password``` _MUST be passed_ in addition to the ```--customization-script``` that sets the password manually

Customization script with most of the work arounds:
[install-winrm-vcair-example.bat](https://github.com/vulk/knife-vcair/blob/server-create/install-winrm-vcair-example.bat)

Working command line of  knife-vcair:

```
knife vcair server create
  --winrm-password Password1 \
  --image W2K12-STD-64BIT \
  --bootstrap-protocol winrm \
  --customization-script ./install-winrm-vcair.bat \
  --vcpus 4 \
  --memory 4096
```
