# Research: sources/bpf-next/arch/csky/kernel/vmlinux.lds.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vmlinux.lds.S`
Top-level kernel linker script for C-SKY. It sets entry `_start`, places vector base with 1KB alignment, arranges text/init/percpu/rodata/rwdata/BSS, optionally maps TCM sections into fixed virtual addresses, and emits exception tables/debug sections. Integration is with boot assembly, trap vectors, fixmap/TCM, and section symbols; risks are layout-sensitive features like vector placement and TCM aliasing.
