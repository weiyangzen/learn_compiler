# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/tx.c

Source group: `group-002641-bc146a1b4646`
Grouped report: `Docs/researches/groups/group-002641-bc146a1b4646_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/tx.c`
Falcon TX data path: chooses copy-buffer vs DMA-mapped transmit, manages descriptor rings and completion reclaim, stops/wakes netdev queues, and supports MQPRIO traffic-class setup. High-value functions are `ef4_enqueue_skb`, `ef4_tx_map_data`, `ef4_enqueue_unwind`, `ef4_xmit_done`, `ef4_hard_start_xmit`, and queue lifecycle helpers (`ef4_probe/init/fini/remove_tx_queue`). Dependencies include DMA APIs, BQL/netdev queue APIs, NIC TX ring callbacks, the partner-queue model, and workarounds such as `EF4_WORKAROUND_15592`. Risks are partial-map unwind correctness on failure, subtle memory-ordering around queue stop/wake and `old_read_count`, and the split between software-ring state and hardware push timing when `xmit_more` is active.
