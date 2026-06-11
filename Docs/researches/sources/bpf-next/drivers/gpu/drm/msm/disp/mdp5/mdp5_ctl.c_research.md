# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.c`
- Purpose: CTL pool manager and per-CTL programming layer for MDP5 pipelines, blending, cursor routing, flush/START sequencing, and resource allocation.
- Important symbols: `struct mdp5_ctl` tracks status, encoder-enabled state, pending flush bits, CTL-trigger requirements, and cursor routing; `mdp5_ctl_set_pipeline()` programs interface selection and CTL op mode; `mdp5_ctl_blend()` writes per-mixer layer register composition; `mdp5_ctl_commit()` handles SW fixups, deferred flush accumulation, CTL-trigger flushing, and optional START signaling; `mdp5_ctlm_request()` allocates CTLs with a booking policy.
- Dependencies/integration: Uses `mdp5_cfg` flush masks and LM counts, shared `resource_lock` in `mdp5_kms`, pipeline structs from CRTC/encoder code, and `mdp_irq`-driven commit completion polling elsewhere.
- Risks: `ctl_write/read()` ignore `reg_offset` and rely on `REG_MDP5_CTL_*` macros encoding the CTL ID, as noted by TODO; `fix_sw_flush()` only covers one shared-bit case (cursor/LM), so other shared flush encodings would need explicit additions; CTL booking policy is hard-coded around interface numbers 1/2.
- Study notes: This is the file that explains why some atomic updates defer `start=false` until encoder enable. `pending_ctl_trigger` is the key mechanism that forces CTL register flushes when blend/cursor state changed.
