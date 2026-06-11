# Research: sources/bcc/tools/netqtop.c

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/netqtop.c`
- Purpose: eBPF program for per-queue TX/RX packet distribution and throughput stats on a selected network interface.
- Important symbols/config: `name_map` stores the target interface name, `tx_q`/`rx_q` aggregate `queue_data`, `name_filter()` compares interface name using a `union name_buf`, and `updata_data()` buckets packet sizes into coarse ranges.
- Dependencies/integration: consumed by `netqtop.py` via `src_file`; hooks `net:net_dev_start_xmit` and `net:netif_receive_skb` tracepoints and depends on helpers like `skb_rx_queue_recorded()`.
- Risks/study notes: `updata_data()` appears to classify by integer division equality (`len / 64 == 0`, etc.), so bucket boundaries are effectively `<64`, `<512`, etc., despite label text; TX path reads `skb->queue_mapping` directly while RX path must handle missing queue annotations.
