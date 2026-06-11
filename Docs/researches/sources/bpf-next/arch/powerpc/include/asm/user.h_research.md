# Research: sources/bpf-next/arch/powerpc/include/asm/user.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/user.h`
Purpose: declares the legacy `struct user` core-dump descriptor with register image and memory segment metadata. Dependencies/integration: used by core dump / debugger compatibility layers, built on ptrace register structs and page sizing; risk/study note: comments show this is gdb-facing ABI, so field order/size is compatibility-sensitive even if some fields are obsolete.
