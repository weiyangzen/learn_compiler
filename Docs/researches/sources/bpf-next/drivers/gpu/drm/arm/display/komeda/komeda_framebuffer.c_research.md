# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_framebuffer.c`
- Purpose: Komeda framebuffer object creation and validation, including AFBC layout checks and DMA address calculation.
- Important symbols/configuration: `komeda_fb_create`, `komeda_fb_afbc_size_check`, `komeda_fb_none_afbc_size_check`, `komeda_fb_check_src_coords`, `komeda_fb_get_pixel_addr`, `komeda_fb_is_layer_supported`.
- Dependencies/integration: builds on DRM GEM DMA helpers, `komeda_format_caps`, and chip bus-width info from `komeda_dev`.
- Risks/study notes: AFBC validation is strict about alignment, header/body offset, and object size. Error cleanup must drop GEM refs correctly. This file is the main ABI guard between userspace framebuffer parameters and hardware expectations.
