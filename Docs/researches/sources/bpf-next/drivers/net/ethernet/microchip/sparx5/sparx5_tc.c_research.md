# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_tc.c`
- Purpose: top-level TC offload dispatcher for clsact blocks and supported qdiscs (`mqprio`, `tbf`, `ets`).
- Important symbols: static callback list `sparx5_block_cb_list`; `sparx5_tc_setup_block()` binds ingress/egress callbacks; `sparx5_tc_get_layer_and_idx()` maps qdisc parent handles to scheduler layer/SE index; `sparx5_port_setup_tc()` is the ndo entry.
- Dependencies: matchall and flower handlers from `sparx5_tc_{matchall,flower}.c`, QoS helpers from `sparx5_qos.c`, and Linux flow block / qdisc offload APIs.
- Integration role: netdev `ndo_setup_tc` funnels all TC configuration through this file before reaching VCAP or QoS backends.
- Risks: only specific binder types and qdiscs are supported; root vs queue-handle mapping is hardcoded; ETS validation requires reversed `priomap` and nonzero weights for DWRR bands.
- Study notes: TBF on `TC_H_ROOT` maps to layer 2 port scheduler, while child queue handles map to layer 0 queue scheduler elements.
