# Research: sources/bpf-next/arch/powerpc/include/asm/video.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/video.h`
Purpose: PowerPC override for framebuffer page protection selection via `pgprot_framebuffer()`. Dependencies/integration: delegates to `__phys_mem_access_prot()` and then includes generic video helpers; risk/study note: the arch-specific mapping policy lives entirely in that protection helper.
