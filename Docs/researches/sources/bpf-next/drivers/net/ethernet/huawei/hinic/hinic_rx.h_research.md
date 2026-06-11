# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_rx.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_rx.h`
- Purpose: declares the logical RX queue wrapper, stats structure, and exported init/cleanup/stats APIs.
- Important symbols: checksum status masks `HINIC_RX_CSUM_OFFLOAD_EN`, `HINIC_RX_CSUM_HW_CHECK_NONE`, `HINIC_RX_CSUM_IPSU_OTHER_ERR`; `struct hinic_rxq_stats`; `struct hinic_rxq`.
- Dependencies: depends on `hinic_hw_qp.h` for the hardware RQ object and Linux NAPI/u64-stats infrastructure.
- Integration role: this is the interface used by `hinic_main.c` to create per-queue RX wrappers and by stats aggregation code to read queue counters safely.
- Risks: `alloc_skb_err` is defined but unused in the visible implementation, suggesting either dead accounting or missing instrumentation.
- Study notes: the queue object is intentionally thin; most behavior lives in `hinic_rx.c` and in the unseen hardware RQ helpers.
