# Research: sources/bpf-next/drivers/gpu/drm/xe/display/xe_initial_plane.c

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_initial_plane.c`
Bridges firmware/boot-programmed initial scanout state into xe display. Important behavior includes early vblank wait by polling `PIPE_FRMTMSTMP`, reconstructing an initial BO from GGTT/stolen programming, validating dGFX initial-plane DM-bit and VRAM bounds, creating a framebuffer over that BO, pinning it to GGTT, and exporting through `xe_display_initial_plane_interface`; dependencies include display plane/fb helpers, GGTT/MMIO, and stolen/fbdev policy. Integration role is boot display takeover; risks are platform-specific assumptions about BAR/stolen layout and the possibility of discarding the initial plane if stolen-memory policy rejects large fbdev buffers.
