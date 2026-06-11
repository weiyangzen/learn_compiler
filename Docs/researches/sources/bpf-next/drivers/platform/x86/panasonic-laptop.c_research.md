# Research: sources/bpf-next/drivers/platform/x86/panasonic-laptop.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/panasonic-laptop.c`
- Purpose: legacy Panasonic laptop ACPI hotkey/brightness/platform-feature driver with input, backlight, sysfs, optical-drive power, and resume-state restoration.
- Important symbols/configuration: ACPI methods `HINF`, `SQTY`, `SINF`, `SSET`, `\\_SB.ECWR`; `struct pcc_acpi` stores cached SINF-derived state; `panasonic_keymap[]` maps firmware hotkeys; `pcc_attr_group` exposes many sysfs controls; `pcc_backlight_ops` routes vendor backlight control.
- Dependencies/integration: integrates with ACPI notify handlers, backlight core, sparse-keymap input, optional ACPI video ownership checks, i8042 filtering for duplicate volume keys, and an auxiliary platform device for optical-drive power control.
- Risks: state is cached in `pcc_acpi` and replayed on resume, so stale values or failed ACPI writes can desync software vs firmware; several sysfs stores ignore ACPI call return values after validation; `acpi_pcc_retrieve_biosdata()` trusts `SQTY`/`SINF` consistency except for a guarded off-by-one workaround.
- Study notes: the driver is built around the SINF package. Probe reads `SQTY`, allocates `sinf`, populates input/backlight/sysfs, then installs ACPI and i8042 hooks.
