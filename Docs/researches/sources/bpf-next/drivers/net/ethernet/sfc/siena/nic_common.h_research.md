# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/nic_common.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic_common.h`
- Purpose: common inline NIC helpers and shared declarations for event/descriptor access, generic probe/init wrappers, interrupt utilities, register/stats helpers, and TX empty/push heuristics.
- Important symbols: `efx_event()`, `efx_event_present()`, `efx_tx_desc()`, `efx_rx_desc()`, `efx_nic_tx_is_empty()`, `efx_nic_may_push_tx_desc()`, `efx_update_diff_stat()`, plus prototypes for interrupt, buffer, register, and stats helpers.
- Dependencies: `net_driver.h`, `efx_common.h`, `mcdi.h`, `ptp.h`.
- Integration role: small abstraction layer between generic code and `efx_nic_type` callbacks; many hot-path callers use these inlines instead of touching raw callbacks/register state directly.
- Risks: `efx_event_present()` relies on an all-ones clear convention and DMA ordering assumptions; `efx_nic_tx_is_empty()` is intentionally conservative and may return false negatives; `efx_nic_may_push_tx_desc()` clears `empty_read_count` as part of its decision.
- Study notes: these helpers explain several later fast-path decisions in RX/TX/PTP code.
