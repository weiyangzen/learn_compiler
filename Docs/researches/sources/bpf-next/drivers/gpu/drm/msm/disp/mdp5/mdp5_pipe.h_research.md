# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_pipe.h`
- Purpose: SSPP object/state definitions and allocator prototypes.
- Important symbols: `SSPP_MAX`, `struct mdp5_hw_pipe`, `struct mdp5_hw_pipe_state`, `mdp5_pipe_assign()`, `mdp5_pipe_release()`, `mdp5_pipe_init()`.
- Dependencies: generated pipe enum `mdp5_pipe`, DRM plane type.
- Integration role: shared type layer for pipe assignment, plane programming, and SMP accounting.
- Risks: `SSPP_MAX` is a local workaround because the generated XML header lacks it; if the enum grows, this header must stay in sync.
- Study notes: `blkcfg` caches per-plane SMP block counts on the pipe object after assignment, which the plane checker uses to detect reallocations.
