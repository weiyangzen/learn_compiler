# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_initial_plane.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_initial_plane.c`
Purpose: reconstructs BIOS/firmware-programmed primary plane state during init so seamless boot/hand-off can reuse the existing framebuffer when possible. Important symbols: `intel_initial_plane_config()` iterates active CRTCs, `intel_find_initial_plane_obj()` either allocates backing storage through `display->parent->initial_plane->alloc_obj()` or reuses another CRTC’s object if the base address matches, and `plane_config_fini()` tears down temporary config/framebuffer state. Dependencies: parent display interface hooks (`get_initial_plane_config`, `setup`, `fixup_initial_plane_config`, `config_fini`, `vblank_wait`), framebuffer/view helpers, frontbuffer tracking, plane state helpers, and CRTC enumeration. Integration role: boot-time state import layer between low-level platform-specific initial-plane discovery and normal atomic plane state. Risks/study notes: unsupported modifiers fall back to object reuse or plane disable; a failure leaves the plane explicitly disabled to avoid visible-active/null-FB inconsistencies; shared-BIOS-FB detection is simple address equality.
