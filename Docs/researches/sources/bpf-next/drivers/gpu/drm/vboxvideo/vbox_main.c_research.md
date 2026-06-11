# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_main.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_main.c`
- Purpose: hardware/transport initialization beyond PCI setup: capabilities reporting, VBVA acceleration setup, host feature probing, and overall HW init/fini.
- Important symbols: `vbox_report_caps`, `vbox_accel_init/fini`, `have_hgsmi_mode_hints`, `vbox_check_supported`, `vbox_hw_init`, `vbox_hw_fini`.
- Dependencies/configuration: uses VBE I/O registers, HGSMI query helpers, VBVA buffer setup/enable APIs, guest heap mapping constants, and `pcim_iomap_range`.
- Integration role: prepares the HGSMI guest heap, queries host configuration, sizes screen count, allocates per-CRTC VBVA buffers, and enables acceleration before KMS objects are created.
- Risks: driver hard-fails if modern mode-hint support is absent; available VRAM is manually reduced for guest heap and per-screen VBVA buffers, so accounting bugs would misplace framebuffers/transport regions.
- Study notes: capability reporting is sent twice because `VIDEO_MODE_HINTS` must be advertised separately according to the comment.
