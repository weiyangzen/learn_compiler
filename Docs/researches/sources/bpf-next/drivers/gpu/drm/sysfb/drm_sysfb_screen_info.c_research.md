# Research: sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_screen_info.c

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/drm_sysfb_screen_info.c`
Purpose: helper functions for parsing legacy `screen_info` framebuffer descriptions.

- Important symbols: `drm_sysfb_get_width_si()`, `drm_sysfb_get_height_si()`, `drm_sysfb_get_memory_si()`, `drm_sysfb_get_stride_si()`, `drm_sysfb_get_visible_size_si()`, plus internal `drm_sysfb_get_validated_size0()`.
- Dependencies: `screen_info_resources()`, DRM format pitch helpers, page alignment.
- Integration role: shared by EFI and VESA sysfb frontends.
- Risks/study notes: visible size is page-aligned `height * stride`, not simply pixel-area bytes; helper returns NULL for missing memory resource and negative ints for invalid geometry, so caller error paths differ by API.
