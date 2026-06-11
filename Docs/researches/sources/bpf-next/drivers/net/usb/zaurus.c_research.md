# Research: sources/bpf-next/drivers/net/usb/zaurus.c

Source group: `group-002713-53fb83ad5d4c`
Grouped report: `Docs/researches/groups/group-002713-53fb83ad5d4c_research.md`

## `sources/bpf-next/drivers/net/usb/zaurus.c`

- Purpose: usbnet-based minidriver for Sharp Zaurus and compatible devices that fake CDC Ethernet/MDLM compliance and require Zaurus/Belcarra framing quirks.
- Important symbols/config:
  - `zaurus_tx_fixup()`: appends Ethernet CRC32 trailer; allocates expanded skb if tailroom is insufficient.
  - `zaurus_bind()`: increases `hard_header_len` by 6 and sets `rx_urb_size`, then delegates to `usbnet_generic_cdc_bind()`.
  - `blan_mdlm_bind()`: parses class-specific MDLM descriptors in `cur_altsetting->extra`, validates GUIDs (`safe_guid`, `blan_guid`), checks framing capability bits, then falls back to `usbnet_get_endpoints()`.
  - `driver_info` instances: `zaurus_sl5x00_info`, `zaurus_pxa_info`, `olympus_mxl_info`, `bogus_mdlm_info`.
  - USB match table `products[]`: binds specific vendor/product/interface-class combinations to the right `driver_info`.
- Dependencies:
  - Built on `usbnet.c` exported entry points: `usbnet_probe`, `usbnet_disconnect`, suspend/resume, endpoint discovery, and CDC helpers such as `usbnet_generic_cdc_bind()` / `usbnet_cdc_unbind()`.
  - Uses CDC/MDLM descriptor layouts from `<linux/usb/cdc.h>`, CRC32 API, and USB interface metadata.
- Integration role:
  - This file is almost entirely policy and device-ID matching layered onto usbnet. It teaches the generic framework how to cope with noncompliant devices by adjusting framing and descriptor parsing rather than reimplementing transport.
- Risks:
  - Descriptor parsing trusts raw `extra` buffers; malformed or vendor-divergent MDLM descriptors will reject the device with `-ENODEV`.
  - The framing assumption is narrow: `blan_mdlm_bind()` only accepts a constrained `bmDataCapabilities` pattern, so variants with additional bits may fail despite being related hardware.
  - Transmit path always appends CRC, so interoperability depends on those device quirks being correct.
- Study notes:
  - Compare `zaurus_bind()` versus `blan_mdlm_bind()` to see the two discovery modes: standard CDC helper path vs manual pseudo-MDLM validation.
  - The `FLAG_POINTTOPOINT | FLAG_FRAMING_Z` combination is the main integration hook into usbnet behavior.
