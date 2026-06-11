# Research: sources/bpf-next/arch/sh/include/asm/page.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/page.h`
- Purpose/key symbols: Core SH page/address model: hugepage size selection, alias detection, `pte_t/pgprot_t/pgd_t` layout, physical memory base/offset, `PAGE_OFFSET`, `__pa/__va`, uncached/cached address transforms, PFN macros, and page copy helpers.
- Dependencies/integration/risks: Depends on VDSO page constants, uncached mapping support, PMB mode, and X2TLB page-table width. This is ABI-critical MM code; risks include 29-bit vs 32-bit translation differences, uncached alias handling, and pte type-width divergence under `CONFIG_X2TLB`.
