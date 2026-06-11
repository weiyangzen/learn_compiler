# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.c

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_tm.c`
Purpose: PF traffic-management implementation for scheduler hierarchy, queue/qset/priority/PG mappings, shaping, DWRR weights, pause/PFC programming, backpressure groups, and per-vport TC/RSS layout updates.

Important symbols/configuration: shaper math in `hclge_shaper_para_calc`, setup flows `hclge_tm_schd_init`, `hclge_tm_init_hw`, `hclge_tm_schd_setup_hw`, pause/PFC helpers (`hclge_mac_pause_en_cfg`, `hclge_pfc_pause_en_cfg`, `hclge_pause_setup_hw`), mapping functions (`hclge_up_to_tc_map`, `hclge_dscp_to_tc_map`, `hclge_vport_q_to_qs_map`), and many getter/debug query routines.

Dependencies: command opcodes/structs from `hclge_cmd.h` and `hclge_tm.h`, `hclge_main.h` for topology/state, `hclge_comm_rss.h` for RSS reinit in `hclge_reset_tc_config`, and device-version/capability gates via `hnae3`.

Integration role: this is the scheduler and flow-control policy engine for the PF. It translates `tm_info`, `hw_tc_map`, per-vport `kinfo->tc_info`, and device capabilities into firmware commands configuring the hardware transmit hierarchy and pause behavior.

Risks: behavior is highly version- and mode-dependent (`TC_BASE` vs `VNET_BASE`, DCB-supported vs not, V2 vs V3+). Queue-set encoding/decoding is bit-packed and easy to break. `hclge_tm_pri_vnet_base_shaper_qs_cfg` computes shaper params but does not write them, suggesting an intentionally incomplete helper or dead code path worth verifying elsewhere. Much of the setup is imperative and order-sensitive.

Study notes: understand the hierarchy first: user priority -> TC -> PG -> port, with qsets binding vports/queues into the tree. `hclge_tm_vport_tc_info_update` is the bridge between scheduler policy and queue layout exposed to upper layers. Pause/PFC handling is intertwined with TM because per-TC backpressure uses the same topology.
