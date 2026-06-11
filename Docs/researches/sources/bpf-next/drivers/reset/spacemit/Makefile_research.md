# Research: sources/bpf-next/drivers/reset/spacemit/Makefile

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/Makefile`
- Purpose: build wiring for SpacemiT reset objects.
- Key symbols/config: common code is emitted as `reset-spacemit-common.o`; K1 and K3 variant drivers each build as separate objects when enabled.
- Dependencies/integration: common object is independently selectable because K1/K3 `select` it from Kconfig.
- Risks/study notes: no composite module; linkage model assumes variant drivers import common exported probe symbol.
