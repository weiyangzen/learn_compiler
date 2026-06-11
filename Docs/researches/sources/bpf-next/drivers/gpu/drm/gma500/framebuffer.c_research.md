# Research: sources/bpf-next/drivers/gpu/drm/gma500/framebuffer.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/framebuffer.c`
Purpose: generic modeset/framebuffer glue for gma500. Important symbols: `psb_user_framebuffer_create()` validating known RGB-like formats and 64-byte pitch alignment, `psb_setup_outputs()` creating scaling/backlight properties and assigning `possible_crtcs`/clone masks by encoder type, `psb_modeset_init()`, and `psb_modeset_cleanup()`. Dependencies/integration: central bridge between chip-specific `ops->output_init` and generic CRTC init; it also enables errata hooks after outputs exist. Risks/study notes: clone/CRTC mask logic is hardcoded by output type, and fb creation deliberately rejects YUV/unknown formats and pitches not aligned to hardware requirements.
