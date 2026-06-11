# Research: sources/bpf-next/drivers/iio/potentiometer/Makefile

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/potentiometer/Makefile`
- Purpose/integration: build glue for all digital potentiometer drivers in this directory.
- Key symbols/config: maps each Kconfig symbol to its object (`ad5110.o`, `mcp4131.o`, `x9250.o`, etc.).
- Risks/study notes: purely mechanical, but the alphabetical-order note matters for maintenance consistency.
