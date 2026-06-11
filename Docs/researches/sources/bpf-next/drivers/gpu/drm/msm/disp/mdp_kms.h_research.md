# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp_kms.h`
- Purpose: generic MDP KMS wrapper types, IRQ helper declarations, capability bits, and CSC API.
- Important symbols: `struct mdp_kms_funcs`, `struct mdp_kms`, `struct mdp_irq`; capability defines `MDP_CAP_*`, `MDP_PIPE_CAP_*`, `MDP_LM_CAP_*`; `pipe_supports_yuv()`; `enum csc_type` and `struct csc_cfg`.
- Dependencies: `msm_kms`, list/clock/platform infrastructure, `mdp_format.h`, generated common XML header.
- Integration role: variant-independent contract that `mdp5_kms` extends and that generic helpers operate on.
- Risks: comments still mention `mdp4_irq` in `irq_list`, indicating some historical carryover; no encapsulation around capability bits, so callers must keep semantics aligned.
- Study notes: `mdp_kms_init()` wires the variant function table and initializes IRQ bookkeeping before delegating to `msm_kms_init()`.
