# Research: sources/bpf-next/drivers/reset/sti/Kconfig

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/sti/Kconfig`
- Purpose: minimal Kconfig gate for STi reset support.
- Key symbols/config: `STIH407_RESET` is available under `ARCH_STI || COMPILE_TEST`.
- Dependencies/integration: no user-visible submenu; intended for built-in SoC support.
- Risks/study notes: only STiH407 is represented here.
