# Research: sources/bpf-next/arch/m68k/include/asm/video.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/video.h`
Purpose: framebuffer page-protection adjustment. Key symbols: `pgprot_framebuffer()`, uses Sun3 nocache or `_PAGE_NOCACHE030/_PAGE_NOCACHE_S`. Integration/risk/study: MMIO framebuffer mappings are forced uncached/serialized according to CPU family.
