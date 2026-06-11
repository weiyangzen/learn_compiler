# Research: sources/bpf-next/drivers/zorro/Kconfig

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/Kconfig`
- Purpose: defines `CONFIG_ZORRO_NAMES`, an optional built-in device-name database for Zorro devices.
- Dependencies/integration: depends on `ZORRO`; help text notes the database inflates image size but is freed after boot. Study note: this option only affects user-facing naming, not core bus enumeration.
