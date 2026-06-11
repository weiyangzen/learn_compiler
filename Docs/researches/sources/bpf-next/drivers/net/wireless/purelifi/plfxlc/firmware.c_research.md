# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/firmware.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/firmware.c`
- Purpose: vendor-specific firmware/FPGA download and device identity retrieval for pureLiFi devices.
- Important symbols: `plfxlc_download_fpga`, `plfxlc_download_xl_firmware`, `plfxlc_upload_mac_and_serial`, internal USB control helpers `send_vendor_request`/`send_vendor_command`.
- Dependencies/integration: uses firmware loader API, USB control/bulk messaging, bit reversal for FPGA bitstreams, and vendor/product IDs plus protocol constants from `usb.h`/`intf.h`.
- Risks/study notes: many USB vendor requests ignore return values; FPGA path allocates/frees per block and assumes firmware format from file layout; `file.total_size = get_unaligned_le32(&fwp->size)` in XL path reads from the `size` field’s address, which is unusual and worth checking carefully.
