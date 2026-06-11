# Research: sources/bpf-next/drivers/iio/proximity/Makefile

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/proximity/Makefile`
- Purpose: Object list for proximity/lightning IIO drivers.
- Key symbols/configuration: `obj-$(CONFIG_...) += ...` lines map Kconfig symbols to module objects, with a comment requiring alphabetical order.
- Dependencies/integration: includes standalone drivers and shared `sx_common.o`; file names match the module names described in Kconfig.
- Risks/study notes: no build logic beyond symbol-to-object mapping.
