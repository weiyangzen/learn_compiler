# Research: sources/bpf-next/arch/sparc/include/asm/video.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/video.h`
Purpose: framebuffer/video arch helpers. It defines a sparc32 `pgprot_framebuffer()` no-op, optional `video_is_primary_device()`, and wraps `fb_memcpy_*`/`fb_memset_io` around SBus IO helpers before including generic video support. Integration is with framebuffer drivers on SPARC buses; risk is mainly reliance on SBus-specific IO helpers and the fact that sparc32 does not alter framebuffer page protections here.
