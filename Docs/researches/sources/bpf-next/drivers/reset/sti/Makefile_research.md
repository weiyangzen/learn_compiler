# Research: sources/bpf-next/drivers/reset/sti/Makefile

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/sti/Makefile`
- Purpose: build list for STi reset support.
- Key symbols/config: enabling `CONFIG_STIH407_RESET` builds both SoC description file `reset-stih407.o` and shared syscfg core `reset-syscfg.o`.
- Dependencies/integration: reflects a two-layer design: generic syscfg engine plus SoC-specific channel tables.
- Risks/study notes: both objects are always linked together for the symbol.
