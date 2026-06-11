# Research: sources/bpf-next/drivers/platform/x86/classmate-laptop.c

Source group: `group-003081-1408909074bb`
Grouped report: `Docs/researches/groups/group-003081-1408909074bb_research.md`

## `sources/bpf-next/drivers/platform/x86/classmate-laptop.c`
- Purpose: legacy ACPI driver set for Intel Classmate laptops, covering accelerometer(s), tablet-mode switch, backlight, WLAN rfkill, and extra hotkeys.
- Important symbols/config:
  - ACPI HIDs identify several logical devices: accelerometer v1/v4, tablet switch, combined backlight/rfkill (`IPML200`), and function buttons.
  - `struct cmpc_accel` tracks sensitivity, g-select, and open/closed state for accelerometer devices.
  - V4 accelerometer uses 4-argument `ACMD`; older hardware uses 2-argument `ACMD`.
- Dependencies/integration:
  - Uses ACPI driver registration, input devices, backlight, rfkill, sysfs attributes, and PM callbacks.
  - Each ACPI function block is implemented as a separate `acpi_driver`.
- Integration role:
  - Provides kernel-standard interfaces for multiple vendor ACPI objects that firmware exposes separately rather than through one umbrella device.
- Risks:
  - Heavy reliance on undocumented ACPI methods (`ACMD`, `TCMD`, `GRDI`, `GWRI`) and magic opcodes.
  - Several code paths store per-device state indirectly through `dev_set_drvdata()` on nested device objects; lifetime is simple but easy to misread.
  - Some return values are coarse (`-ENXIO`, `-EIO`, `-1`) and ACPI failures are not richly surfaced.
- Study notes:
  - Best read as five mini-drivers in one file: accel v4, accel legacy, tablet mode, backlight/rfkill, and hotkeys.
  - The file shows older kernel-driver style: manual allocation/registration, per-ACPI-driver glue, and direct sysfs file creation rather than newer devm/helper-heavy patterns.
