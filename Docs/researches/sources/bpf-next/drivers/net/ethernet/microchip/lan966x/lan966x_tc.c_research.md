# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc.c`
- Purpose: central TC offload dispatcher for qdiscs and classifier blocks.
- Important symbols: `lan966x_tc_setup_qdisc_*()` wrappers for `mqprio`, `taprio`, `tbf`, `cbs`, and `ets`; block callbacks `lan966x_tc_block_cb_ingress()` / `*_egress()`; and `lan966x_tc_setup_block()` using `flow_block_cb_setup_simple()`.
- Dependencies: Linux TC core (`pkt_cls`, `pkt_sched`), per-feature helpers (`lan966x_mqprio_add`, `lan966x_taprio_add`, `lan966x_tc_flower`, `lan966x_tc_matchall`, etc.), and the static callback list `lan966x_tc_block_cb_list`.
- Integration role: this is the `ndo_setup_tc`-style entry point that routes Linux TC operations to the correct LAN966X offload backend.
- Risks/study notes: only clsact ingress/egress block binders are supported; `port->tc.ingress_shared_block` is recorded only for ingress blocks in this visible code; unsupported setup types fail fast with `-EOPNOTSUPP`, so feature negotiation happens by omission rather than partial fallback.
