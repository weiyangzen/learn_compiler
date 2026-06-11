# Research: sources/bpf-next/arch/x86/include/asm/video.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/video.h`
Purpose: x86 framebuffer/video arch hooks. Important symbols: `pgprot_framebuffer()` for mapping framebuffer memory with appropriate page protections, and optional `video_is_primary_device()` under `CONFIG_VIDEO`. Dependencies: `linux/types.h`, `asm/page.h`, and `asm-generic/video.h`. Integration role: exposes x86-specialized mmap/probing helpers to generic video code. Risk: behavior details are elsewhere; this header’s main significance is that x86 overrides default framebuffer pgprot handling.
