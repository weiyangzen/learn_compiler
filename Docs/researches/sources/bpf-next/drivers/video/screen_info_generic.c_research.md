# Research: sources/bpf-next/drivers/video/screen_info_generic.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/screen_info_generic.c`
- Purpose: generic helpers deriving I/O/memory resources and pixel-format metadata from firmware `struct screen_info`.
- Important symbols/config: `screen_info_resources()` maps video types to resource arrays; `__screen_info_lfb_bits_per_pixel()` reconciles ambiguous firmware depth/BPP reporting; `screen_info_pixel_format()` exports a `struct pixel_format`.
- Dependencies: `screen_info_video_type()`, `__screen_info_lfb_base/size`, and pixel-format helpers/macros from included headers.
- Integration role: lets generic sysfb / firmware-fb users discover resource ownership and format without arch-specific duplication.
- Risks: only a subset of `VIDEO_TYPE_*` values is supported; unsupported types return `-EINVAL`; VGA/EGA resource layout depends on `orig_video_mode` heuristics.
- Study notes: direct-color BPP computation intentionally takes the max of channel endpoints and reported depth to paper over EFI/VBE inconsistencies.
