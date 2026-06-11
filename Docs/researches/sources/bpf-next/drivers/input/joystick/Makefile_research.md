# Research: sources/bpf-next/drivers/input/joystick/Makefile

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/joystick/Makefile`
- Purpose: build map for joystick drivers.
- Important symbols/configuration: one `obj-$(CONFIG_...) += ...` line per driver or subdirectory, including `iforce/`.
- Dependencies: directly mirrors Kconfig symbols.
- Integration role: fastest inventory of concrete driver source filenames and optional subtrees.
- Risks/study notes: no runtime behavior; helpful when correlating Kconfig options to actual module/object names.
