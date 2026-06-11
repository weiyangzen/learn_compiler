# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_crtc.c

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_crtc.c`
Implements Mali-DP CRTC logic: clock validation, runtime-PM-backed enable/disable, atomic validation for gamma/CTM/scaling/rotation-memory, custom CRTC state duplication, and vblank IRQ control. Key symbols are the gamma `segments[]` table, `malidp_generate_gamma_table()`, `malidp_crtc_atomic_check_gamma()`, `malidp_crtc_atomic_check_ctm()`, `malidp_crtc_atomic_check_scaling()`, and `malidp_crtc_atomic_check()`. Integration depends on custom `malidp_crtc_state`, hardware callbacks from `malidp_hw`, and the writeback connector mask tweak; risks are the rotation-memory ordering assumption, gamma requiring grayscale-only LUTs, CTM range conversion complexity, and scaling engine support for only one plane at a time.
