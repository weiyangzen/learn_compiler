# Research: sources/bpf-next/drivers/usb/serial/iuu_phoenix.h

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/iuu_phoenix.h`
- Purpose: command/constant header for the Infinity USB Unlimited Phoenix device protocol.
- Important symbols/configuration:
  - Device identity: `IUU_USB_VENDOR_ID`, `IUU_USB_PRODUCT_ID`, timeout constant.
  - Command opcodes for reader control: firmware/product queries, state register, LED, delays, reset, VCC, UART enable/disable, I2C writes, UART RX/TX/change, AVR/PIC/EEPROM programming commands.
  - Error/status codes: `IUU_OPERATION_OK`, `IUU_*_ERROR`, `IUU_INVALID_*`.
  - Serial framing/timing constants: parity modes, stop bits, encoded baud presets, clock frequencies, card-in indicators, VCC modes.
- Dependencies:
  - Included directly by `iuu_phoenix.c`.
  - No structures; this is a pure numeric protocol map.
- Integration role:
  - Defines the binary ABI between the driver and device firmware, including both smartcard/UART functions and broader programmer features.
- Risks:
  - Mixed-purpose header exposes many commands unused in this file subset; easy to send the wrong opcode without higher-level validation.
  - Names reflect device-specific semantics rather than kernel abstractions, so misuse is likely without cross-reading call sites.
- Study notes:
  - Most driver logic in `iuu_phoenix.c` is simple buffer construction using these constants.
  - The header suggests the hardware supports far more than the tty-facing path implemented here.
