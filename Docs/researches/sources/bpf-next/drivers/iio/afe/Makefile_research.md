# Research: sources/bpf-next/drivers/iio/afe/Makefile

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/afe/Makefile`
- Purpose: build glue for AFE drivers.
- Important symbols/config: `obj-$(CONFIG_IIO_RESCALE) += iio-rescale.o`.
- Dependencies: local Kconfig symbol.
- Integration role: compiles the rescale pseudo-driver when enabled.
- Risks: none.
- Study notes: single-object Makefile.
