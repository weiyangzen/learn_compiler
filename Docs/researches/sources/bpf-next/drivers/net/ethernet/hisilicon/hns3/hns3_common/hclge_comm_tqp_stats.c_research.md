# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.c

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.c`
- Purpose: shared per-TQP statistics helper for ethtool-style stats collection. It updates RX/TX queue counters from firmware, exports string tables, and serializes stats into a flat `u64` array.
- Important symbols: `hclge_comm_tqps_update_stats()` issues `HCLGE_OPC_QUERY_RX_STATS` and `HCLGE_OPC_QUERY_TX_STATS` per queue; `hclge_comm_tqps_get_stats()` and `hclge_comm_tqps_get_strings()` export the shadow state; `hclge_comm_reset_tqp_stats()` zeros the shadow counters.
- Dependencies/integration: operates on `handle->kinfo.tqp[]`, converting `struct hnae3_queue *` back to `struct hclge_comm_tqp` with `container_of`; uses the common command path for hardware fetches; count sizing comes from `kinfo->num_tqps`.
- Behavior notes: exported stat order is all TX packet counters first, then all RX packet counters; string names are `txq%u_pktnum_rcd` and `rxq%u_pktnum_rcd`; hardware returns 32-bit values in `desc.data[1]`, which are accumulated into 64-bit software counters.
- Risks/study notes: accumulation means wrap handling depends on polling cadence and semantics of the firmware counters; a single command failure aborts the loop and leaves later queues stale; callers must ensure `kinfo->tqp[]` really points at `hclge_comm_tqp.q`.
