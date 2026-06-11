# Research: sources/bpf-next/arch/x86/video/video-common.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/video/video-common.c`
Purpose: common x86 video helpers for framebuffer page protections and primary-device detection. Important symbols: `pgprot_framebuffer()`, `video_is_primary_device()`. Dependencies: PCI, sysfb primary display info, VGA arbitration, cache-mode helpers. Integration role: shared runtime helpers used by x86 video drivers. Risks/study notes: `video_is_primary_device()` falls back from VGA default device to resource matching against boot screen info.
