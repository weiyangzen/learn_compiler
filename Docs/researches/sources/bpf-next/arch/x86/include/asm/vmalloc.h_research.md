# Research: sources/bpf-next/arch/x86/include/asm/vmalloc.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vmalloc.h`
Purpose: x86 support predicates for hugepage-backed `vmap` mappings. Important symbols: `arch_vmap_pud_supported()` on x86_64 requiring `X86_FEATURE_GBPAGES`, and `arch_vmap_pmd_supported()` requiring `X86_FEATURE_PSE`. Dependencies: `asm/cpufeature.h`, `asm/page.h`, `asm/pgtable_areas.h`, and `CONFIG_HAVE_ARCH_HUGE_VMAP`. Integration role: queried by generic vmalloc/vmap code to decide whether larger page-table levels are legal for a given mapping. Risk/study note: the `pgprot_t prot` parameter is currently unused; support is purely CPU-feature based in this header.
