# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/intf.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/intf.h`
- Purpose: low-level wire-format and vendor request constants for pureLiFi USB control/data protocol.
- Important symbols: FPGA/XL vendor request constants, `enum plf_usb_req_enum`, `struct plf_usb_req`, `struct rx_status`, firmware-version/serial lengths.
- Dependencies/integration: shared by `chip.c`, `firmware.c`, and `usb.c`; effectively defines the device-side USB ABI.
- Risks/study notes: this is protocol contract material; local `#define ETH_ALEN 6` duplicates the standard kernel constant and may surprise maintainers.
