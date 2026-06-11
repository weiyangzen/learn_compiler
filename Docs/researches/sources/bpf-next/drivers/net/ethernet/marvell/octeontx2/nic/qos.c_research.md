# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/qos.c`
- Purpose: HTB/QoS software tree management and translation of class hierarchy into NIX transmit scheduler queue topology and shaping configuration.
- Important symbols: `struct otx2_qos_node` is manipulated here via helpers such as `otx2_qos_alloc_root()`, `otx2_qos_sw_create_leaf_node()`, `otx2_qos_txschq_alloc()`, `otx2_qos_txschq_push_cfg()`, and public `otx2_setup_tc_htb()`.
- Dependencies: mailbox `nix_txsch_*` messages, rate encoding from `otx2_get_txschq_rate_regval()`, queue enable/disable helpers in `qos_sq.c`, and Linux TC HTB offload API.
- Integration role: implements the TC HTB control plane used by `otx2_setup_tc()`, managing both software class tree state and hardware scheduler resource allocation.
- Risks: many rollback paths attempt to restore prior scheduler state; partial failures can desynchronize software tree, SQ mapping, and hardware scheduler allocation. The `force` parameter of `otx2_qos_leaf_del_last()` is unused in visible code.
- Study notes: understand the three representations separately: software tree, allocated `otx2_qos_cfg` scheduler resources, and live hardware programming.
