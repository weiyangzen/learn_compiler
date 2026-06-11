# Research: sources/bpf-next/drivers/phy/hisilicon/Makefile

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/Makefile`
- Purpose: Object list mapping HiSilicon PHY Kconfig symbols to source files.
- Important symbols/configuration: Straight `obj-$(CONFIG_...) += ...` bindings for seven drivers.
- Dependencies/integration: Confirms module/object names and build granularity; useful for tracing which Kconfig entry owns which C file.
- Risks/study notes: No surprises here; this file is the authoritative source for compilation wiring within this subdirectory.
