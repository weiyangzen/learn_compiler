# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.h

Source group: `group-002464-8e01288a4315`
Grouped report: `Docs/researches/groups/group-002464-8e01288a4315_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3_common/hclge_comm_tqp_stats.h`
- Purpose: declares the TQP stats data model shared by stats collection and higher-level NIC code.
- Important symbols: `struct hclge_comm_tqp_stats` stores accumulated TX/RX packet counters; `struct hclge_comm_tqp` embeds `struct hnae3_queue q` plus `index`, allocation state, and the device pointer used for DMA-related work elsewhere.
- Configuration details: `HCLGE_COMM_QUEUE_PAIR_SIZE` is fixed at `2`, matching the exported ethtool stat count logic.
- Dependencies/integration: includes `hnae3.h`; the `q` member layout is important because implementation code relies on `container_of(queue, struct hclge_comm_tqp, q)`.
- Risks/study notes: comments note the underlying hardware counters are 32-bit, while software stores them as `u64`; this header is small but effectively defines the binary layout expected by the common stats helpers.
