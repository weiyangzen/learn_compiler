# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.h`
- Purpose: public types and entry point for MDP3 CMDQ submission.
- Important symbols: `struct mdp_cmdq_param` bundles config, frame params, optional compose rectangles, callback, and context; `struct mdp_cmdq_cmd` is the prepared async command object; `mdp_cmdq_send()` submits work.
- Dependencies: CMDQ types and `mtk-img-ipi.h`.
- Integration role: interface between mem2mem/job code and the command-packet builder.
- Risks: callback data ownership/lifetime is implicit; `user_cb_data` exists in the struct but visible callback path forwards only `cmdq_cb_data`.
- Study notes: `pp_idx` tracks which post-processing pipe a command instance belongs to.
