# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.c`
- Purpose: QoS scheduler/shaper support: base-time normalization for TAS/PSFP, leak-group management for token-bucket shaping, DWRR/ETS programming, and top-level QoS init.
- Important symbols: `sparx5_new_base_time()` ensures gate base_time is in the future; internal leak-group helpers manage cyclic linked lists of scheduler elements; `sparx5_tc_tbf_add/del()` translate TBF to HSCH CIR settings; `sparx5_tc_ets_add/del()` translate ETS weights to DWRR costs.
- Dependencies: HSCH hardware registers, global `layers[]` state, TC offload parameter structs, DCB init, and PSFP init.
- Integration role: invoked from `sparx5_tc.c` qdisc offload handlers and during overall QoS initialization; provides the shaping backend for per-port and per-queue schedulers.
- Risks: leak-group state is global static and driver-instance-agnostic; shaping resource bookkeeping walks hardware-linked lists and assumes they are well-formed; `sparx5_lg_get_group_by_rate()` uses per-layer precomputed caps and returns `-1` instead of errno-style codes.
- Study notes: DWRR priorities are reversed because Sparx5 prefers higher indexes; leak-group resolution is derived from hardware leak time, so configured TBF rates are quantized.
