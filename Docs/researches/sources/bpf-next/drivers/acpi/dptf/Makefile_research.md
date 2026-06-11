# Research: sources/bpf-next/drivers/acpi/dptf/Makefile

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/dptf/Makefile`
- Simple build glue: `CONFIG_DPTF_POWER` builds `dptf_power.o`; `CONFIG_DPTF_PCH_FIVR` builds `dptf_pch_fivr.o`.
- There is no composite object or shared helper here; each participant driver is standalone.
- Study note: link structure matches the Kconfig split exactly, so any shared behavior between the drivers is firmware convention rather than shared code in this subset.
