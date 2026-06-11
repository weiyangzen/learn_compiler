# Research: sources/bpf-next/include/linux/screen_info.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/screen_info.h`
- Purpose: helper layer around `uapi/linux/screen_info.h` for decoding boot-time firmware/video metadata into normalized kernel-friendly accessors.
- Important symbols/configuration: inline helpers compute framebuffer presence/base/size, detect VBE non-VGA mode, validate video type, and decode legacy text/video state in `screen_info_video_type()`. Exported helpers include `screen_info_resources()`, `screen_info_pixel_format()`, PCI fixups, and PCI device lookup, gated by `CONFIG_PCI`.
- Dependencies/integration/risk/study notes: depends on UAPI `struct screen_info`, `bits.h`, and optional PCI types; it integrates with early graphics/framebuffer setup and resource enumeration. Risks are architecture/firmware quirks, careful bit-width handling for 64-bit framebuffer bases, and legacy VGA heuristics in `screen_info_video_type()` that can silently fall back to `0`. Study the inline decoding helpers first; they document the normalization rules.
