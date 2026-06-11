# Research: sources/bpf-next/drivers/platform/x86/toshiba_haps.c

Source group: `group-003092-ca4cf6561089`
Grouped report: `Docs/researches/groups/group-003092-ca4cf6561089_research.md`

## `sources/bpf-next/drivers/platform/x86/toshiba_haps.c`
- Purpose: Toshiba HDD Active Protection Sensor driver exposing HDD shock-protection level and reset control for ACPI HID `TOS620A`.
- Important symbols/configuration: `struct toshiba_haps_dev` contains ACPI device and cached `protection_level`; global singleton `toshiba_haps` prevents multiple instances.
- ACPI interface: `_STA` determines whether the HAPS-capable HDD device is actually present; `PTLV` sets protection level `0..3`; `RSSS` resets protection state.
- Integration role: probe sets default protection level `2` (medium), creates sysfs group with `protection_level` and write-only `reset_protection`, installs an ACPI notify handler that forwards events to netlink, and stores device state for suspend/resume.
- Power management: suspend disables protection via `PTLV(0)`; resume restores cached level then resets protection.
- Risks/study notes: feature availability conflates missing device and SSD-only systems; resume overwrites `ret` with reset result, so a failure to restore level could be masked by a successful reset; otherwise this is a compact driver with a narrow ACPI ABI surface.
