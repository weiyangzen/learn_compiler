# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_crtc.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_crtc.c`
Implements DRM CRTC behavior on top of an STI mixer. `sti_crtc_mode_set()` selects main vs aux compositor/pixel clocks, enables them, programs VTG timing, and sets mixer active area; `sti_crtc_disable()` turns background off, disables vblank, and unprepares clocks. `sti_crtc_atomic_flush()` is the key integration point: it walks all planes, enables/disables them in the mixer, commits HQVDP via `sti_vid_commit()`, and arms/sends pending vblank events. `sti_crtc_vblank_cb()` handles VTG top/bottom events, calls `drm_crtc_handle_vblank()`, and only fully disables a mixer once overlay/video planes are disabled. Dependencies: DRM atomic helpers, mixer, compositor, VTG, VID. Risks: plane iteration is global and filtered late; disable sequencing depends on plane status transitions being consistent across other files.
