# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ws.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ws.c`
- Purpose: manages the iRDMA work-scheduler tree per VSI and traffic class, creating a root -> VSI -> TC hierarchy in software and mirroring it to firmware via CQP commands.
- Key symbols/deps: `irdma_ws_add/remove/reset`, `irdma_alloc_node/free_node`, `irdma_ws_cqp_cmd`, `ws_find_node`, `irdma_tc_in_use`; depends on `struct irdma_sc_vsi`, per-UP QoS state, device-global `ws_mutex`, node-ID allocators, and `register_qset/unregister_qset` callbacks into LAN scheduling.
- Risks/study notes: root nodes intentionally use index `0` while children allocate IDs; error unwinding is careful but layered; `irdma_tc_in_use()` only locks `qos[user_pri].qos_mutex` while scanning other UP `qplist`s, so cross-UP emptiness checks rely on external serialization assumptions.
