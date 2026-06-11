# Research: sources/bpf-next/drivers/net/ethernet/sfc/tx_common.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tx_common.h`
- Purpose: shared TX helper declarations and a small inline buffer-state predicate.
- Important symbols: `efx_tx_buffer_in_use()`, enqueue unwind/mapping APIs, completion APIs, and `extern bool efx_separate_tx_channels`.
- Dependencies: types from the rest of the driver.
- Integration role: interface layer between TX producers (`tx.c`, `tx_tso.c`) and common ring code.
- Risks: minimal here; real invariants live in the `.c` file.
- Study notes: `efx_tx_buffer_in_use()` treats option descriptors as in-use even with zero `len`, which matters for completion/error handling.
