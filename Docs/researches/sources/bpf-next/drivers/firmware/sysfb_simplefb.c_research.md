# Research: sources/bpf-next/drivers/firmware/sysfb_simplefb.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/sysfb_simplefb.c`
- Purpose: converts `screen_info` into `simplefb` platform data and resource ranges when firmware’s boot framebuffer matches a supported simplefb pixel layout.
- Important symbols: `sysfb_parse_mode()` only accepts VESA LFB or EFI and matches against `SIMPLEFB_FORMATS` with no alpha/transparency; `sysfb_create_simplefb()` assembles a 64-bit framebuffer base, computes the minimum required mapping length, and creates `simple-framebuffer` with `BOOTFB` memory resource.
- Dependencies/integration: consumed by `sysfb_init()` as the compatibility probe path before legacy framebuffer fallback; uses `simplefb_platform_data`, `screen_info`, and platform-device helpers.
- Risks/study notes: mode acceptance is intentionally strict; VBE `lfb_size` is shifted by 16 bits; resource construction guards against inaccessible VRAM base, undersized VRAM, and end-address overflow.
