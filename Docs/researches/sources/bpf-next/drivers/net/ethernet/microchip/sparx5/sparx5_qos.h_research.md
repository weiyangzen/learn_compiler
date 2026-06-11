# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.h

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_qos.h`
- Purpose: public QoS/traffic-control header defining scheduler constants, shaper/DWRR structs, and exported QoS/TC helper prototypes.
- Important symbols: scheduler geometry (`SPX5_HSCH_LAYER_CNT`, `SPX5_HSCH_L{0,1,2}_SE_CNT`), leak-group count, rate/burst limits, `SPX5_HSCH_L0_GET_IDX(port, queue)`, `struct sparx5_shaper`, `struct sparx5_lg`, `struct sparx5_dwrr`.
- Dependencies: `struct sparx5` / `struct sparx5_port` from main headers and Linux `net_device`.
- Integration role: shared interface between generic TC plumbing (`sparx5_tc.c`) and the scheduler implementation in `sparx5_qos.c`.
- Risks: hardcoded scheduler geometry and limits are ABI-like assumptions for the rest of the driver; callers must convert units correctly before passing TBF/policer values.
- Study notes: shaping burst units are 4096-byte cells (`SPX5_SE_BURST_UNIT`), and hardware DWRR costs are capped at 31.
