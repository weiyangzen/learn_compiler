# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.h`
- Purpose: M2M-specific context definitions and function prototypes.
- Important symbols: `MDP_M2M_SRC/DST`, `struct mdp_m2m_ctrls`, and `struct mdp_m2m_ctx` which owns V4L2 FH, controls, M2M context, per-direction frame counters, `mdp_frameparam`, and `ctx_lock`.
- Dependencies/integration: includes core, VPU, and register-format headers because `mdp_frameparam` and queue handlers span all three layers.
- Risks/study notes: only one `curr_param` lives per file handle, so format/control mutations are shared across queued jobs for that context.
