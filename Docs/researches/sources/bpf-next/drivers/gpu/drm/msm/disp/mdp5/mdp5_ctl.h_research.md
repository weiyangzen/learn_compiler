# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.h

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.h`
- Purpose: Public CTL manager and CTL operation API.
- Important symbols: `mdp5_ctlm_init()`, `mdp5_ctlm_request()`, `mdp5_ctl_set_pipeline()`, `mdp5_ctl_set_encoder_state()`, `mdp5_ctl_set_cursor()`, `mdp5_ctl_blend()`, and flush mask helpers for LM/pipe/cursor/encoder; `MAX_PIPE_STAGE` defines left/right pipe slots per stage.
- Dependencies/integration: Shared by CRTC and encoder code; stage arrays passed into `mdp5_ctl_blend()` are produced by CRTC blend setup.
- Risks: no release API is visible here, so CTL lifetime management is handled elsewhere; callers must know to flush CTL registers after blend/cursor changes.
- Study notes: Minimal but important contract header for understanding MDP5 atomic programming flow.
