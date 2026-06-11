# Research: sources/bpf-next/arch/x86/include/asm/hugetlb.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/hugetlb.h`
Minimal x86 hugetlb hook: huge pages are supported when CPU has `X86_FEATURE_PSE`. Integration is through generic hugetlb code; no extra policy beyond the CPU capability check.
