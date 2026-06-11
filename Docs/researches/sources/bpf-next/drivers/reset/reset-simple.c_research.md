# Research: sources/bpf-next/drivers/reset/reset-simple.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-simple.c`
- Purpose: reusable memory-mapped bitfield reset controller implementation used by many simple SoC reset blocks.
- Key symbols: `reset_simple_update()` computes bank/bit from reset ID and applies active-low semantics; `reset_simple_reset()` supports pulse-style reset when `reset_us` is set; exported `reset_simple_ops` is consumed by other drivers.
- Dependencies/integration: relies on `struct reset_simple_data` from `linux/reset/reset-simple.h`, MMIO resource size to derive default reset count, and OF match data for polarity/offset quirks.
- Risks/study notes: no explicit ID bounds checks inside ops, assuming reset core enforces `nr_resets`; status polarity is separately configurable with `status_active_low`, so consumers must not conflate control and readback polarity.
