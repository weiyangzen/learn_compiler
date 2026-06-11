# Research: sources/bpf-next/drivers/reset/starfive/Makefile

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/Makefile`
- Purpose: build wiring for StarFive reset code.
- Key symbols/config: shared core `reset-starfive-jh71x0.o` plus SoC-specific `jh7100` and `jh7110` frontends.
- Dependencies/integration: both SoC drivers reuse the common registration helper.
- Risks/study notes: the split implies SoC files mostly define register layout and attach point, not core logic.
