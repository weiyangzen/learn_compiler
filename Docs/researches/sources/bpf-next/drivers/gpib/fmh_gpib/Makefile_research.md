# Research: sources/bpf-next/drivers/gpib/fmh_gpib/Makefile

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/fmh_gpib/Makefile`
- Purpose: builds the `fmh_gpib` driver object when `CONFIG_GPIB_FMH` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_FMH) += fmh_gpib.o`.
- Integration role: a single object implements both platform and PCI variants plus accelerated and unaccelerated modes.
- Study notes: unlike simpler drivers, runtime interface choice is central here, not Kbuild-level object selection.
