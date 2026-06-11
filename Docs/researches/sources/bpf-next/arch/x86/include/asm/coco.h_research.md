# Research: sources/bpf-next/arch/x86/include/asm/coco.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/coco.h`
- Purpose: minimal x86 confidential-computing abstraction.
- Important symbols: `enum cc_vendor`, globals `cc_vendor`, `cc_mask`, `cc_get_mask()`, `cc_set_mask()`, `cc_mkenc()`, `cc_mkdec()`, `cc_random_init()`.
- Dependencies/integration: enabled by `CONFIG_ARCH_HAS_CC_PLATFORM`; otherwise compiles to identity/no-op helpers.
- Risks/study notes: header only exposes mask/tag conversion contract; actual encryption semantics live elsewhere.
