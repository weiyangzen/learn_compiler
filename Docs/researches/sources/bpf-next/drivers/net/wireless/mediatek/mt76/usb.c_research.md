# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/usb.c`
- Purpose: common USB transport for mt76, covering vendor control transfers, register access, scatter-gather RX/TX URBs, worker-driven RX/TX status handling, and queue allocation/teardown.
- Important symbols/integration: `__mt76u_vendor_request`, `mt76u_rr/wr/rmw`, `mt76u_alloc_queues`, `mt76u_stop_rx`, `mt76u_stop_tx`, `mt76u_init`; depends on USB core, page pools, `usb_trace`, driver callbacks, and queue ops. Risks/study notes: control accesses serialize on `usb_ctrl_mtx`, RX path has SG and non-SG modes, and stop paths contain recovery logic for device removal or stuck URBs.
