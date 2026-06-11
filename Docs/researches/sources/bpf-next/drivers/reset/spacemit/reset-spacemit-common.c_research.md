# Research: sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.c`
- Purpose: shared implementation for SpacemiT CCU-backed reset controllers exposed as auxiliary devices.
- Key symbols: `spacemit_reset_update()` uses per-reset `assert_mask`/`deassert_mask` from `ccu_reset_data` and writes both bits atomically with `regmap_update_bits()`; `spacemit_reset_probe()` unwraps parent `spacemit_ccu_adev` to obtain regmap.
- Dependencies/integration: depends on `<soc/spacemit/ccu.h>` types and the local header; exports `spacemit_reset_probe` in namespace `"RESET_SPACEMIT"` for K1/K3 auxiliary drivers.
- Risks/study notes: no status/reset op; behavior is fully data-driven, so mixed “assert uses one bit, deassert uses another” hardware is supported.
