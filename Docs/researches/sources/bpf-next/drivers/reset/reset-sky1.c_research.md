# Research: sources/bpf-next/drivers/reset/reset-sky1.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-sky1.c`
- Purpose: CIX Sky1/S5 reset controller using regmap-backed offset/bit tables for a very large set of subsystem resets.
- Key symbols: `sky1_src_signal` tables (`sky1_src_signals`, `sky1_src_fch_signals`) indexed by DT binding enums; `sky1_reset_set()` writes asserted state as zero and deasserted state as bit-set; `sky1_reset_status()` treats cleared bit as asserted.
- Dependencies/integration: depends on syscon/regmap via `device_node_to_regmap()`, DT binding headers for ID layout, and variant selection through OF match data.
- Risks/study notes: assert/deassert/reset helpers ignore `regmap_*` return values and always return success; active-low convention is hard-coded; compatible-to-variant mapping is non-obvious (`sky1-system-control` selects `variant_sky1_fch`, `sky1-s5-system-control` selects `variant_sky1`).
