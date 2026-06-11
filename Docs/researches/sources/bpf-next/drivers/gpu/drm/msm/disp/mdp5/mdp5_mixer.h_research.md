# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.h`
- Purpose: mixer object/state definitions and allocator prototypes.
- Important symbols: `struct mdp5_hw_mixer` stores LM id, caps, ping-pong and DSPP binding, plus `flush_mask`; `struct mdp5_hw_mixer_state` maps mixer slots to owning CRTCs.
- Dependencies: DRM CRTC type and `mdp5_lm_instance` config records.
- Integration role: lightweight shared contract between mixer allocation, CRTC setup, and commit-flush code.
- Risks: fixed state array size of 8 assumes maximum LM count fits; no per-mixer locking because synchronization is expected through atomic state.
- Study notes: `flush_mask` is precomputed at init time, so later commit code can OR masks without inspecting config.
