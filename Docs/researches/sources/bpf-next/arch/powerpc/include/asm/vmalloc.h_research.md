# Research: sources/bpf-next/arch/powerpc/include/asm/vmalloc.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/vmalloc.h`
Purpose: indicates whether huge vmalloc mappings at PUD/PMD level are supported. Dependencies/integration: enabled only with `CONFIG_HAVE_ARCH_HUGE_VMAP` and gated at runtime by `radix_enabled()`; risk/study note: comments explicitly exclude HPT from huge vmalloc support.
