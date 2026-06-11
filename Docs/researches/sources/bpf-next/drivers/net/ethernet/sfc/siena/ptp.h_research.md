# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ptp.h`
- Purpose: public PTP interface for Siena code.
- Important symbols: probe/deferred-channel hooks, timestamp config/info functions, TX/RX event entry points, stats functions, sync-event timestamp attach helper, and `efx_siena_ptp_nic_to_kernel_time()`.
- Dependencies: `linux/net_tstamp.h` and `net_driver.h`.
- Integration role: exposes the PTP subsystem to the rest of the driver while hiding `struct efx_ptp_data` internals.
- Risks/study notes: inline `efx_rx_skb_attach_timestamp()` is gated solely on `channel->sync_events_state == SYNC_EVENTS_VALID`, so callers rely on PTP code to maintain that state correctly.
