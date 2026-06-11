# Research: sources/bpf-next/arch/arm/tools/syscall.tbl

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/tools/syscall.tbl`
- Declarative ABI table for ARM syscall numbers, including `common`, `oabi`, and `eabi` namespaces plus optional compat entry points.
- This file is the source of truth for generated syscall headers and dispatch assembly. Study notes: reserved holes and comments are semantically meaningful, several entries carry OABI-specific shims, and changes here are ABI-sensitive and must preserve numbering.
