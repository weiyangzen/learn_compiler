# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/rx_common.h`
- Purpose: RX common declarations, compile-time sizing constants, and small inline helpers.
- Important symbols: `EFX_RX_MAX_FRAGS`, `EFX_RECYCLE_RING_SIZE_10G`, `efx_rx_buf_va()`, `efx_rx_buf_hash()`, `efx_sync_rx_buffer()`, and prototypes for RX queue, refill, GRO, RSS, filter, and RFS helpers.
- Dependencies: expects `net_driver.h` types/macros and the RX implementation files.
- Integration role: shared interface between RX fast-path code and RX queue/filter management code.
- Risks/study notes: constants here are baked into queue-fill/recycle logic elsewhere, so changing them affects buffer geometry and descriptor assumptions across both `rx.c` and `rx_common.c`.
