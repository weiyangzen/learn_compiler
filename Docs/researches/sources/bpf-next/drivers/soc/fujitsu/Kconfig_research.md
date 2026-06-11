# Research: sources/bpf-next/drivers/soc/fujitsu/Kconfig

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fujitsu/Kconfig`
- Purpose: Kconfig entry for the Fujitsu A64FX diagnostic interrupt driver.
- Important symbols/config: `CONFIG_A64FX_DIAG`, gated by `ARM64` and `ACPI`.
- Dependencies/integration: enables the single driver object built in this directory.
- Risks/study notes: the help text makes clear this is operational/debug support and not a generic platform library.
