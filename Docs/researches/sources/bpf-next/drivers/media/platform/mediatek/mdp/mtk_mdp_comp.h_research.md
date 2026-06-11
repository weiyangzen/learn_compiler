# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.h`
- Purpose: legacy MDP component type enum and state container.
- Important symbols: `enum mtk_mdp_comp_type` with RDMA/RSZ/WDMA/WROT, `struct mtk_mdp_comp` with `list_head`, `device_node`, `clk[2]`, and type.
- Dependencies: Linux list/device-tree/clk types via indirect includes.
- Integration role: shared representation for per-block discovery and clock control.
- Risks: fixed `clk[2]` encodes assumptions about component clock topology.
- Study notes: comments label `MTK_MDP_RSZ` as “Riszer”, showing the file’s age.
