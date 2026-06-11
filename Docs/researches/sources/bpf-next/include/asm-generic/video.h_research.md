# Research: sources/bpf-next/include/asm-generic/video.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/asm-generic/video.h`
Purpose: generic framebuffer/video MMIO helpers and default framebuffer page-protection policy. Key symbols/config: `pgprot_framebuffer()` defaults to `pgprot_writecombine()`, `video_is_primary_device()` defaults false, and `fb_read*`/`fb_write*`/`fb_memcpy_*io`/`fb_memset` wrap raw or relaxed I/O accessors. Dependencies/integration: pulls in MM/page-table and I/O headers, and is intended to be included from arch `<asm/fb.h>`. Risks/study notes: helpers intentionally avoid endian swapping and strict ordering, which is right for framebuffer memory but unsafe for register-style MMIO; arch overrides can replace any helper by predefining its name.
