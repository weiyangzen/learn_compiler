# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_flow.c`
- Purpose: owns TC flow-block lifecycle for Prestera and dispatches classifier operations to flower or matchall backends.
- Important symbols/config: global `prestera_block_cb_list`; `prestera_flow_block` creation/destruction helpers; callback multiplexer `prestera_flow_block_cb()` handles `TC_SETUP_CLSFLOWER` and `TC_SETUP_CLSMATCHALL`; bind/unbind logic tracks per-port bindings and optional ACL ruleset binding.
- Dependencies: Linux flow block API plus Prestera ACL, flower, matchall, and SPAN modules.
- Integration role: `prestera_main.c` forwards `ndo_setup_tc(TC_SETUP_BLOCK)` here. A flow block may be shared across ports, with driver callbacks reference-counted by `flow_block_cb_*`.
- Risks: state spans shared blocks, per-port bindings, matchall mirror state, and ACL templates, so teardown ordering matters; `prestera_setup_flow_block_unbind()` destroys matchall state on any unbind, affecting the whole block; binding lookup is linear list traversal.
- Study notes: `ruleset_zero` is treated as the signal that a block is “bound” from ACL perspective; ingress/egress are split into distinct block instances via `port->ingress_flow_block` / `egress_flow_block`.
