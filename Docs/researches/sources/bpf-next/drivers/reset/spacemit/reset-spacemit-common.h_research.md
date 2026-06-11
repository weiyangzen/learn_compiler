# Research: sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.h

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.h`
- Purpose: shared data-model/header for SpacemiT reset drivers.
- Key symbols: `struct ccu_reset_data { offset, assert_mask, deassert_mask }`, controller wrapper `ccu_reset_controller`, and convenience macro `RESET_DATA(...)`.
- Dependencies/integration: included by common code and SoC variant tables; probe prototype is shared across auxiliary drivers.
- Risks/study notes: the abstraction assumes regmap-backed registers and per-reset masks only; no room for per-reset status or timing quirks in current design.
