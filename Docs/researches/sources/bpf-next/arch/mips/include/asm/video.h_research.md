# Research: sources/bpf-next/arch/mips/include/asm/video.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/video.h`
- Framebuffer/video arch glue adding `pgprot_framebuffer()` and 64-bit `fb_readq/fb_writeq` that generic helpers cannot synthesize for MIPS.
- `pgprot_framebuffer()` unconditionally selects noncached mappings.
- Study note: the comment highlights a broader architectural gap: MIPS lacks generic `__raw_` I/O macro integration expected by asm-generic video helpers.
