# Research: sources/bpf-next/drivers/reset/tegra/Makefile

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/tegra/Makefile`
- Purpose: build wiring for the Tegra BPMP reset adapter.
- Key symbols/config: `reset-bpmp.o` is built when `CONFIG_RESET_TEGRA_BPMP` is enabled.
- Dependencies/integration: single-file implementation.
- Risks/study notes: no separate common layer.
