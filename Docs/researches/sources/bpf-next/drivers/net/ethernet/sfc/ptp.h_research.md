# Research: sources/bpf-next/drivers/net/ethernet/sfc/ptp.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ptp.h`
- Purpose: public PTP interface for the rest of the driver.
- Important symbols: probe/remove, timestamp config getters/setters, TX classification/transmit entry points, event handlers, stats hooks, sync-event RX timestamp attach, datapath start/stop, and `efx_ptp_nic_to_kernel_time()`.
- Integration/risk/study: the inline `efx_rx_skb_attach_timestamp()` explicitly gates attachment on `SYNC_EVENTS_VALID`, showing the dependency on sync-event subscription state. This header is the main boundary between generic RX/TX paths and the PTP subsystem.
