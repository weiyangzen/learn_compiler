# Research: sources/bpf-next/drivers/macintosh/Makefile

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/macintosh/Makefile`
- Purpose: Build map for Macintosh-specific drivers.
- Important symbols/config: composes feature families such as ADB controllers, PMU/SMU support, thermal drivers, rack-meter LEDs, and `ams/`.
- Dependencies/integration: mirrors the Kconfig feature decomposition, with multi-object aggregates for Windfarm variants and AMS.
- Risks/study notes: several features reuse common objects across multiple machine-specific targets, so shared bugs can surface under many configs.
