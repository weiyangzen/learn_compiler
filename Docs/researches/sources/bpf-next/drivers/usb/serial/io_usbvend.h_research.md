# Research: sources/bpf-next/drivers/usb/serial/io_usbvend.h

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/io_usbvend.h`
- Purpose: large vendor-protocol header defining USB vendor/product IDs, historical Edgeport manufacturing/boot descriptors, EPiC compatibility structures, TI I2C descriptor formats, and firmware/image constants.
- Important symbols/configuration:
  - VID/PID space: `USB_VENDOR_ID_ION`, many `ION_DEVICE_ID_*` and `ION_DEVICE_ID_TI_*` constants, OEM/device/generation helper macros.
  - Firmware transport constants: `EDGE_FW_BULK_MAX_PACKET_SIZE`, interrupt/bulk sizes, vendor EP0 requests.
  - Legacy descriptor layouts: `edge_compatibility_descriptor`, `edge_manuf_descriptor`, `edge_boot_descriptor`.
  - TI I2C formats: `ti_i2c_desc`, `ti_i2c_firmware_rec`, `ti_i2c_image_header`, `edge_ti_manuf_descriptor`.
  - TI image/type constants: `UMP5152`, `UMP3410`, `I2C_DESC_TYPE_*`, `TI_GET_CPU_REVISION`, `TI_MAX_I2C_SIZE`.
- Dependencies:
  - Shared protocol header for `io_ti.c`; some structures/macros appear legacy and broader than what this driver subset uses.
  - Uses kernel integer types and packed annotations.
- Integration role:
  - Defines the on-device ROM/I2C schema and USB identifier namespace the driver matches against.
  - Supplies the firmware-record semantics used by update/validation code in `io_ti.c`.
- Risks:
  - Header mixes generations and multiple protocol eras; only part is used by the TI driver, so it is easy to misread dead/legacy definitions as active behavior.
  - ABI stability matters: comments explicitly say it must remain in sync with firmware and backward-compatible.
  - Packed descriptor structs and checksum rules are critical; any mismatch would corrupt firmware or mis-parse descriptors.
- Study notes:
  - Separate it mentally into three regions: USB IDs, legacy Edgeport descriptors, TI I2C image schema.
  - The `edge_ti_manuf_descriptor` at the end is the most directly relevant structure for `io_ti.c`.
