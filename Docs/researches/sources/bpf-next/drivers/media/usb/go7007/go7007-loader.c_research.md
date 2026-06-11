# Research: sources/bpf-next/drivers/media/usb/go7007/go7007-loader.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/go7007/go7007-loader.c`
- Purpose: minimal USB firmware-loader driver for devices that first enumerate as Cypress FX2-based bootloaders and need external firmware before the main `go7007` driver can bind.
- Important symbols: `struct fw_config` table maps vendor/product IDs to one or two firmware files; `MODULE_FIRMWARE()` publishes those blobs to userspace firmware loaders.
- Core flow: `go7007_loader_probe()` validates the device has exactly one USB configuration, finds the matching firmware entry, then calls `request_firmware()` and `cypress_load_firmware(..., CYPRESS_FX2)` once or twice depending on `fw_name2`.
- Dependencies/integration: depends on USB core, firmware API, and `<cypress_firmware.h>`. Device IDs are separate from the runtime GO7007 IDs, so this module is strictly pre-boot transport.
- Integration role: after successful download the device is expected to re-enumerate in a different personality for the real driver; this loader itself does not keep state.
- Risks/study notes: failures collapse to `-ENODEV` with generic “probe failed”. No retries or checksum logic are visible; correctness depends entirely on the firmware blobs and Cypress loader helper.
