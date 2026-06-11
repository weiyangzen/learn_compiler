# Research: sources/bpf-next/include/uapi/linux/screen_info.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/screen_info.h`
- Purpose: packed boot-time video/firmware display descriptor shared from early boot/setup code.
- Important symbols/config: `struct screen_info` field offsets are annotated in comments; video type constants `VIDEO_TYPE_*`, `VIDEO_FLAGS_NOCURSOR`, capability bits `VIDEO_CAPABILITY_*`.
- Dependencies/integration: consumed by low-level boot, framebuffer, EFI, and architecture setup paths.
- Risks: packed layout and fixed offsets are ABI-critical; fields like `lfb_base` plus `ext_lfb_base`/capability bits require combining for 64-bit framebuffers.
- Study notes: this is effectively a firmware handoff record, not a general graphics API.
