# Research: sources/bpf-next/drivers/reset/reset-uniphier.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-uniphier.c`
- Purpose: main UniPhier reset controller driver covering system, MIO/SD, peripheral, and analog reset domains across many SoCs via static reg/bit tables.
- Key symbols: `uniphier_reset_data` tuples `(id, reg, bit, flags)` terminated by `UNIPHIER_RESET_END`; `UNIPHIER_RESETX` marks active-low entries; ops linearly scan the table for a matching ID and then `regmap_write_bits()` / `regmap_read()`.
- Dependencies/integration: parent node must be a syscon; OF match selects a per-compatible table; `nr_resets` is computed as `max(id)+1`, allowing sparse ID spaces.
- Risks/study notes: linear search per operation is simple but table-size dependent; active-low inversion is done on the written/read value, not by separate control/status flags.
