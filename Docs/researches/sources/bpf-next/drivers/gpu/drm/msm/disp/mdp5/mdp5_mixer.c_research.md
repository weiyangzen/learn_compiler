# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.c`
- Purpose: layer-mixer allocation/release logic for CRTCs and mixer object construction.
- Important symbols: `lm_right_pair[]` encodes source-split-capable LM pairs; `mdp5_mixer_assign()` selects a free mixer meeting capability requirements and optionally a right-side partner; `mdp5_mixer_release()` clears ownership; `mdp5_mixer_init()` builds static mixer descriptors.
- Dependencies: global atomic state via `mdp5_get_global_state()`, mixer state tables in `mdp5_global_state`, DRM CRTC identity, hardware config `mdp5_lm_instance`.
- Integration role: assigns scarce LM hardware during atomic check so CRTCs can later program pipeline topology and flush masks correctly.
- Risks: pairing knowledge is hard-coded to two combinations; `get_right_pair_idx()` can return `-EINVAL` if config/hardware pairing diverges from the table; allocator prefers pairable mixers, which is pragmatic but not globally optimal.
- Study notes: ownership is tracked per mixer index, not by LM ID directly; the allocator tolerates reusing the same mixer for the same CRTC across atomic updates.
