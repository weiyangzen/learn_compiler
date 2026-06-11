# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_kms.h`
- Purpose: shared MDP5 KMS types, state containers, register accessors, IRQ/plane/CRTC/encoder prototypes, and small hardware mapping helpers.
- Important symbols: `struct mdp5_kms`, `struct mdp5_global_state`, `struct mdp5_plane_state`, `struct mdp5_crtc_state`, `struct mdp5_interface`, `struct mdp5_encoder`; inline helpers `mdp5_write()`, `mdp5_read()`, `intf2vblank()`, `lm2ppdone()`, `pipe2nclients()`.
- Dependencies: `msm_kms`, `mdp_kms`, generated XML register headers, config/pipe/mixer/CTL/SMP headers, DRM private object/atomic types.
- Integration role: the internal ABI for the whole MDP5 subtree; it defines how atomic DRM state carries hardware assignments and how other modules reach MMIO and IRQ mask metadata.
- Risks: `mdp5_write/read` hard-warn if `enable_count <= 0`, so any missed power sequencing becomes noisy; array sizes (`hwmixers[8]`, `intfs[5]`) are fixed by assumed hardware bounds.
- Study notes: `glob_state` is explicitly the cross-object allocator state for shared hardware; command-mode DSI vblank is modeled as ping-pong read-pointer IRQ rather than INTF VSYNC.
