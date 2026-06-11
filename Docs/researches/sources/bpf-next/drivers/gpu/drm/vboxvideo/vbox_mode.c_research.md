# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_mode.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_mode.c`
- Purpose: KMS object creation and atomic update logic for VirtualBox CRTCs, connectors, primary planes, and optional hardware cursor planes.
- Important symbols: `vbox_do_modeset`, `vbox_set_view`, `vbox_set_up_input_mapping`, `vbox_crtc_set_base_and_mode`; plane helpers `vbox_primary_atomic_*`, `vbox_cursor_atomic_*`; object init helpers `vbox_create_plane`, `vbox_crtc_init`, `vbox_encoder_init`, `vbox_connector_init`; `vbox_mode_init/fini`.
- Dependencies/configuration: heavily uses DRM atomic helpers, GEM VRAM/shadow plane helpers, EDID helpers, HGSMI display/input/cursor commands, VBVA dirty-rectangle transport, and VBE register programming for CRTC 0 compatibility.
- Integration role: this is the display-facing half of the driver; it maps DRM state transitions to host-visible screen/view configuration and incremental framebuffer updates.
- Risks: mode programming spans both legacy VBE registers and HGSMI messages; input-mapping behavior depends on detecting whether all CRTCs share one framebuffer; cursor upload builds a synthetic mask from alpha and assumes a host ABI threshold `> 0xf0000000`.
- Study notes: dirty rectangles are sent through per-CRTC VBVA buffers in `vbox_primary_atomic_update`; cursor moves are ignored unless the sprite image changes; generated EDID encodes the preferred mode and a mode-derived serial number.
