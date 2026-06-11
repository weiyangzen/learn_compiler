# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-flower.c

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-flower.c`
- Purpose: TC flower/matchall offload support for DPAA2 switch filter blocks, covering ACL-style actions and mirroring.
- Important symbols: `dpaa2_switch_flower_parse_key` converts flow dissector matches into `dpsw_acl_key`; `dpaa2_switch_acl_tbl_add_entry/remove_entry` maintain ordered ACL precedence in hardware and a linked list in software; `dpaa2_switch_cls_flower_replace/destroy` and `dpaa2_switch_cls_matchall_replace/destroy` are the main offload entry points.
- Dependencies/configuration: uses flow dissector / TC action APIs, DPSW ACL and reflection MC APIs, and switch-private list/block structures from `dpaa2-switch.h`. Mirroring is limited by a single switch-wide mirror port.
- Integration role: this is the switch’s policy offload layer, translating Linux TC rules into DPSW ACL entries or ingress reflection rules and keeping software ordering/cookie tracking coherent with hardware precedence.
- Risks: supported key/action space is intentionally narrow; precedence maintenance rewrites neighboring ACL entries when inserting/removing, so failures mid-update are delicate; mirroring validates VLAN membership per port and rejects multiple mirror destinations.
- Study notes: separate the two pipelines mentally: ACL entries program `dpsw_acl_*`, mirror entries program `dpsw_if_add/remove_reflection`. Cookie-indexed linked lists are the software source of truth for later destroy operations.
