# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_encoder.c

Source group: `group-001716-53c5bf342284`
Grouped report: `Docs/researches/groups/group-001716-53c5bf342284_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_encoder.c`
- Purpose: Common MDP5 encoder implementation that dispatches between video-mode and command-mode behavior and binds a CTL plus interface to a DRM encoder.
- Important symbols: `mdp5_vid_encoder_mode_set()` programs generic INTF timing and panel format registers; `mdp5_vid_encoder_enable()/disable()` toggle timing engine and CTL encoder state; `mdp5_encoder_atomic_check()` injects `ctl` and `pipeline.intf` into CRTC state and sets `defer_start` on full modesets; `mdp5_encoder_set_intf_mode()` switches DSI between command/video mode.
- Dependencies/integration: Coupled to `mdp5_cmd_encoder.c`, CTL helpers, CRTC pipeline state, connector BPC info, and MDP5 INTF register model.
- Risks: DSI path refuses active-low sync polarity and silently leaves them unset; `enable()` re-runs mode set from current CRTC state, so mode programming is split across atomic check/enable paths; panel format uses a hard-coded base (`0x2100`) plus BPC-dependent low bits.
- Study notes: The encoder is the bridge where CRTC state learns which interface/CTL it is driving. `defer_start` is the visible mechanism that coordinates full modesets with later encoder enable.
