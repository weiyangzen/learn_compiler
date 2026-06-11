# Research: sources/bpf-next/drivers/net/wwan/mhi_wwan_ctrl.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/mhi_wwan_ctrl.c`
- Purpose: generic MHI-based WWAN control-port driver that exposes MHI channels such as AT/QMI/MBIM/NMEA as WWAN ports.
- Important symbols: `struct mhi_wwan_dev` tracks port, MHI device, RX budget, and refill work; `mhi_wwan_ctrl_start()` prepares transfer and seeds RX buffers; `mhi_wwan_ctrl_tx()` queues TX and applies `wwan_port_txoff()` on full queues; `mhi_ul_xfer_cb()` and `mhi_dl_xfer_cb()` complete UL/DL transfers.
- Dependencies/integration: depends on MHI core queueing APIs, WWAN port APIs, workqueues, skb destructor callbacks, and the channel ID table `mhi_wwan_ctrl_match_table`.
- Risks/study notes: RX buffer budget is intentionally coupled to skb lifetime via `__mhi_skb_destructor()` to avoid unbounded allocations; start/stop must coordinate `MHI_WWAN_RX_REFILL` under `rx_lock`.
