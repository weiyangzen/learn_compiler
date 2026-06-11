# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Makefile

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/Makefile`
Purpose: build list for omap2 DSS display-side drivers.

Important symbols/configuration: maps each Kconfig symbol to its object file.

Dependencies/integration role: straightforward glue from configuration to compilation.

Risks: none.

Study notes: the list matches the panel/encoder/connector separation seen in the source files.
