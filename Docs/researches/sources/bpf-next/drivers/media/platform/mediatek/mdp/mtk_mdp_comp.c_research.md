# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_comp.c`
- Purpose: component-level init/deinit and simple clock gating helpers for legacy MDP function blocks.
- Important symbols: `mtk_mdp_comp_init()` grabs DT node reference and per-node clocks; `mtk_mdp_comp_clock_on/off()` enable/disable up to two clocks; RDMA is the only component allowed two clocks.
- Dependencies: OF clock APIs and `mtk_mdp_comp.h`.
- Integration role: used by core probe to discover sibling hardware blocks and manage their clocks during PM transitions.
- Risks: on clock acquisition failure, previously acquired clocks are not explicitly released here; deinit only drops node reference.
- Study notes: the “component” abstraction is lightweight: just DT node, clock array, and type.
