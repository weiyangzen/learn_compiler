# Research: sources/bpf-next/drivers/net/ipa/gsi_trans.c

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi_trans.c`
- Purpose: Transaction engine layered on top of GSI rings, handling resource reservation, SGL/DMA mapping, TRE formatting, batching, completion, and per-channel transaction pools.
- Important symbols/configuration: `struct gsi_tre`, pool allocators (`gsi_trans_pool_*`), transaction-state movers, reservation accounting with `tre_avail`, alloc/add/commit/free APIs, `gsi_trans_tre_fill()`, `gsi_channel_trans_cancel_pending()`, and single-byte read helpers.
- Dependencies/integration: Works with `gsi.c` via `gsi_private.h`, with IPA command code via `ipa_cmd.h`, and with IPA completion callbacks via `ipa_gsi_trans_complete()`/`ipa_gsi_trans_release()`. Channel properties like `trans_tre_max` and ring counts come from `gsi_channel` setup, itself derived from `ipa_data`.
- Risks: Pool allocation is monotonic/bump-pointer and correctness depends on TRE reservation discipline rather than explicit frees; `gsi_trans_cmd_add()` ignores its `buf` parameter and relies on caller-filled payload memory; transaction state progression uses wraparound arithmetic on `u16` indices and is easy to break with off-by-one changes.
- Study notes: The crucial abstraction is “reserve TREs first, then all other resources become guaranteed”; commit may defer ringing the doorbell to batch transactions, and completion is driven by mapping the last TRE of each transaction back from the event ring.
