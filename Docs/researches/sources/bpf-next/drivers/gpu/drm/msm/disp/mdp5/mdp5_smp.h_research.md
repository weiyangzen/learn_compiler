# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_smp.h`
- Purpose: public SMP state definitions and API surface.
- Important symbols: `struct mdp5_smp_state` contains global usage bitmap, per-client bitmaps, and `assigned`/`released` pipe masks for two-phase commit handling.
- Dependencies: `mdp5_smp_state_t`, `MAX_CLIENTS`, DRM printer, `mdp5_smp_block` config.
- Integration role: atomic-state payload shared by plane assignment and commit hooks.
- Risks: `assigned`/`released` are `unsigned long`, so supported pipe count is implicitly bounded by machine word width.
- Study notes: header comments explain the most important semantic: SMP register updates must split between prepare and complete because hardware state is not double-buffered.
