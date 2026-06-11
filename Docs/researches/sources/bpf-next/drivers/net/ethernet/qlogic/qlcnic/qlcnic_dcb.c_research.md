# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.c

Source group: `group-002626-da71859bf5dc`
Grouped report: `Docs/researches/groups/group-002626-da71859bf5dc_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_dcb.c`
- Purpose: DCB/DCBX support, including firmware capability query, parsing CEE-style traffic-class/PFC/app parameters, asynchronous update handling, and exposing results via `dcbnl`.
- Important symbols/configuration: `qlcnic_dcb_ops` vtables for 82xx vs 83xx, `qlcnic_register_dcb()`, `qlcnic_dcb_data_cee_param_map()`, `qlcnic_82xx_dcb_query_cee_param()`, `qlcnic_83xx_dcb_query_cee_param()`, `qlcnic_dcb_fill_cee_*()` helpers, and the exported `dcbnl_rtnl_ops`.
- Dependencies: uses mailbox commands `QLCNIC_CMD_DCB_QUERY_CAP` and `QLCNIC_CMD_DCB_QUERY_PARAM`, Linux DCB core APIs (`dcb_setapp`, `dcb_getapp`, `dcbnl_cee_notify`), delayed work, and adapter generation checks (`qlcnic_82xx_check` / `qlcnic_83xx_check`).
- Integration role: converts firmware DCB payloads into driver-owned `qlcnic_dcb_cfg` state, then wires that state into netdev DCB callbacks so user space can inspect negotiated capabilities and peer/application mappings.
- Risks and study notes: 82xx and 83xx encode the same concepts differently, so the decode macros matter; `qlcnic_dcb_prio_count()` returns the first set priority, not a population count; `qlcnic_dcb_cee_peer_get_pg()` indexes `peer->tc_cfg[i]` inside a `k` loop, which looks suspicious; most functionality is read-mostly and gated on `QLCNIC_DCB_STATE`, so failures often degrade to “feature absent” rather than explicit errors.
