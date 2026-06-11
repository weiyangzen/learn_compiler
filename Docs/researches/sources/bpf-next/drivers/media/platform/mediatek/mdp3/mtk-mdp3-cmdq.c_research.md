# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-cmdq.c`
- Purpose: command-queue assembly and submission engine for MDP3 pipelines.
- Important symbols: `struct mdp_path` tracks resolved component contexts plus config/compose state; `mdp_cmdq_prepare()` builds a `cmdq_pkt`; `mdp_path_config()` and `mdp_path_config_subfrm()` walk per-frame and per-subframe component ops; `mdp_cmdq_send()` prepares one or two parallel pipelines and submits them through mailbox/CMDQ.
- Dependencies: CMDQ/mailbox APIs, mutex APIs, MDP3 config/component/core/m2m headers, and `mtk-img-ipi.h`.
- Integration role: converts firmware-generated `img_config` + runtime frame params into executable CMDQ packets, handles clock/mutex prep, and cleans up asynchronously from CMDQ callbacks.
- Risks: heavy platform-conditional union access; output-disable logic reads `frame.output_disable` twice for both output/tile decisions; callback cleanup is complex and duplicated between normal and queue-work failure paths; correctness depends on `cmd->comps[0]` identifying pipeline mutex choice.
- Study notes: dual-pipeline jobs are selected by stream type via `__get_pp_num()`, and the code uses `cmdq_pkt_jump_rel(..., mdp->cmdq_shift_pa[pp_idx])` to chain/loop packet execution.
