# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cfg.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cfg.h`
- Purpose: public declarations for the MDP3 SoC config database.
- Important symbols: exported `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, `mt8195_mdp_driver_data`, plus component-id conversion helpers.
- Dependencies: Linux types and forward declarations of `mdp_dev` and `enum mtk_mdp_comp_id`.
- Integration role: lets the rest of MDP3 consume the declarative platform database without including its implementation.
- Risks: helper semantics depend entirely on the correctness of `mdp_cfg_data.c` tables.
- Study notes: this is the main external face of the large cfg-data file.
