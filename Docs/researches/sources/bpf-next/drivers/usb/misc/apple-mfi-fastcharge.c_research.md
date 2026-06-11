# Research: sources/bpf-next/drivers/usb/misc/apple-mfi-fastcharge.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/misc/apple-mfi-fastcharge.c`
Purpose: device-level USB driver exposing Apple MFi fast-charge control as a `power_supply` device.

Important symbols/configuration:
- Matches Apple vendor ID at USB-driver level, then narrows to product IDs `0x12nn` in `mfi_fc_match()`.
- `struct mfi_device` stores `usb_device`, `power_supply`, dynamically copied `power_supply_desc`, and current `charge_type`.
- Charge types supported:
  - `POWER_SUPPLY_CHARGE_TYPE_TRICKLE` -> `0 mA`
  - `POWER_SUPPLY_CHARGE_TYPE_FAST` -> `2500 mA`
- `apple_mfi_fc_set_charge_type()` issues a vendor USB control request (`0x40`) with the current encoded in both `wValue` and `wIndex`.

Dependencies/integration:
- Uses the USB device-driver API (`usb_device_driver`, not interface driver) and Linux power-supply subsystem.
- Runtime PM is used around property writes.

Risks:
- Protocol assumptions are minimal but opaque: one vendor request with duplicated current fields.
- Initial state is always trickle in software; no hardware query exists.
- The driver is only appropriate for Apple devices matching the MFi product-ID convention.

Study notes:
- Integration is intentionally small: USB transport plus power-supply property mapping.
- `generic_subclass = 1` indicates matching at device-driver level, not per interface.
