# Research: sources/bpf-next/arch/x86/include/asm/kmsan.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/kmsan.h`
Implements x86-specific KMSAN metadata lookup for CPU entry area and uninstrumented physical/virtual address validity helpers. It is hot-path sanitizer support, so functions are inline and avoid recursive instrumentation; the notable risk is preemption handling around `pfn_valid()` to avoid KMSAN-induced recursion.
