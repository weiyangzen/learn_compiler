# Research: sources/bpf-next/drivers/platform/x86/toshiba_bluetooth.c

Source group: `group-003092-ca4cf6561089`
Grouped report: `Docs/researches/groups/group-003092-ca4cf6561089_research.md`

## `sources/bpf-next/drivers/platform/x86/toshiba_bluetooth.c`
- Purpose: separate Toshiba ACPI Bluetooth rfkill driver for ACPI HID `TOS6205`, handling Bluetooth attach/detach and power sequencing through ACPI methods.
- Important symbols/configuration: `struct toshiba_bluetooth_dev` caches ACPI device, rfkill handle, and three status booleans derived from `BTST`; bit definitions are `BT_KILLSWITCH_MASK`, `BT_PLUGGED_MASK`, and `BT_POWER_MASK`.
- ACPI interface: `_STA` validates that the advertised device is real; `BTST` reads current status; `AUSB` + `BTPO` enable Bluetooth; `BTPF` + `DUSB` disable it.
- Integration role: probe allocates rfkill device `"Toshiba Bluetooth"`, seeds hw state from killswitch status, registers ACPI notify handler, and updates rfkill state on notifications and resume.
- Dependencies: ACPI platform driver model and rfkill subsystem only; this is intentionally narrower than `toshiba_acpi.c`.
- Risks/study notes: rfkill callback refuses to act when killswitch is off (`!bt_dev->killswitch` returns 0), matching firmware semantics but making software state subordinate to hardware; remove path forcibly disables Bluetooth regardless of previous state.
