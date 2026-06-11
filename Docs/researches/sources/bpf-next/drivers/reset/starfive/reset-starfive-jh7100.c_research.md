# Research: sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7100.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7100.c`
- Purpose: JH7100-specific frontend over the shared JH71x0 reset core.
- Key symbols: assert/status register offsets, `jh7100_reset_asserted[4]` bitmap describing which status bits read as `1` when asserted (exceptions to the default inverted-status convention), and probe calling `reset_starfive_jh71x0_register()`.
- Dependencies/integration: uses DT binding reset IDs from `starfive-jh7100.h` and built-in probe helper `builtin_platform_driver_probe`.
- Risks/study notes: the `asserted[]` table is subtle but essential; status interpretation is not uniform across lines.
