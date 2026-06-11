# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/unistd.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/unistd.h`
Purpose: top-level UAPI syscall-number selector that includes generated 32-bit or 64-bit syscall tables based on `__powerpc64__`. Dependencies/integration: user-visible syscall ABI entry point; risk/study note: generated headers are the real source of numbering.
