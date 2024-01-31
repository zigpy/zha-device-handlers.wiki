> [!NOTE]
> If you’re looking for **general information** on the zha-device-handlers project or for **how to contribute**, then please see the **[README](https://github.com/zigpy/zha-device-handlers/blob/dev/README.md)** instead.

# About this Wiki

For now, this wiki is meant to collect non-code documentation on quirky devices.
This may be things like:

* device support status, e.g., fully supported, supported with certain caveats, etc.
* tips on how to work with a device, e.g., how to get into pairing mode
* information on manufacturer-specific features
* links to further information which may help developers to improve the support of a device, for example:
  - descriptions of manufacturer-specific clusters/attributes
  - old/incomplete pull requests
  - code in similar projects like [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters)

## Organization

Device information should be organized in the same way as quirks implementations, i.e., by device manufacturer.
Manufacturer-specific wiki page names should correspond to [`zhaquirks`](https://github.com/zigpy/zha-device-handlers/tree/dev/zhaquirks) subpackage names, e.g., `ikea.md` for the `zhaquirks.ikea` Python package.
To make it easier to change the wiki structure later, put all manufacturer-specific wiki pages into the top-level `manufacturers` directory.


# Devices by Manufacturer

* [Schneider Electric](manufacturers/schneiderelectric.md)