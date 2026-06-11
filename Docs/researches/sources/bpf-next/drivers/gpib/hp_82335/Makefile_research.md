# Research: sources/bpf-next/drivers/gpib/hp_82335/Makefile

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/hp_82335/Makefile`
- Purpose: builds the HP 82335 driver when `CONFIG_GPIB_HP82335` is enabled.
- Important symbols/config: `obj-$(CONFIG_GPIB_HP82335) += hp82335.o`.
- Integration role: this is a single-driver object for one TMS9914-based board family.
- Study notes: unlike the NEC7210-derived backends, this family routes through the `tms9914` helper layer.
