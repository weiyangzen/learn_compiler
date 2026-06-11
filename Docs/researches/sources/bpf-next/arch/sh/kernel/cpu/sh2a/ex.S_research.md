# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/ex.S

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/ex.S`
SH-2A vector table generator supporting 512 exception numbers in two 256-entry banks. Two trampoline families map low and high exception numbers into `exception_handler`, reflecting the expanded SH-2A exception space.
