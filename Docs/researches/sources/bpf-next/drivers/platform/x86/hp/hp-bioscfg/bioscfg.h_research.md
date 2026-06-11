# Research: sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/bioscfg.h

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/bioscfg.h`
- Purpose: shared ABI/header for the `hp-bioscfg` module family.
- Important symbols/config: GUID constants, WMI command enums, BIOS error codes, per-attribute data structs (`string_data`, `integer_data`, `enumeration_data`, `ordered_list_data`, `password_data`, `secure_platform_data`), and global `bioscfg_priv`.
- Dependencies/integration: centralizes prototypes for all sibling `.c` files and provides macro generators for sysfs show/store boilerplate and instance lookup.
- Risks/study notes: macro-heavy design hides cross-file dependencies such as required `validate_*_input()` and `update_*_value()` symbols; buffer-size constants cap what firmware data is retained, so oversized BIOS content is truncated rather than fully represented.
