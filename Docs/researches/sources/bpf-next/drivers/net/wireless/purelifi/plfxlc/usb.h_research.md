# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/usb.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/usb.h`
- Purpose: shared USB transport definitions for pureLiFi.
- Important symbols: vendor/product IDs, timeout and packet-size constants, station flags/indexing, `struct plfxlc_usb_rx`, `struct plfxlc_usb_tx`, `struct plfxlc_usb`, endpoint enums, helper casts and transport prototypes.
- Dependencies/integration: central header for `usb.c`, `chip.*`, `mac.*`, and firmware logic.
- Risks/study notes: review together with `usb.c` for queue/timer semantics; `DEVICE_LIFI_XC` and `DEVICE_LIFI_XL` share enum value `1`, so `driver_info` does not distinguish those two devices.
