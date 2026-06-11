# Research: sources/bpf-next/drivers/input/serio/Makefile

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/Makefile`
- Purpose: build manifest wiring each `CONFIG_SERIO_*` symbol to its object files.
- Important symbols/configuration: `obj-$(CONFIG_SERIO)` builds `serio.o`; remaining lines map individual host drivers such as `altera_ps2.o`, `ambakmi.o`, `apbps2.o`, `arc_ps2.o`, `gscps2.o`.
- Dependencies: Kconfig symbol values.
- Integration role: ties the Kconfig menu to actual compilation units; useful for understanding which low-level serio hosts exist in this repo subset.
- Risks: none visible; purely declarative.
- Study notes: this file is the quickest inventory of serio backends available to consume PS/2 traffic.
