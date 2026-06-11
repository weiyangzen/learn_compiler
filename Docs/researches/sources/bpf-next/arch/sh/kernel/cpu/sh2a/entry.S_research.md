# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/entry.S

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/entry.S`
SH-2A exception entry/restore path. It resembles SH-2 but uses SH-2A-specific bit instructions (`bld.b`, `bst.b`, `movmu.l`, `movml.l`) and a simpler single-CPU `__cpu_mode`/`__current_thread_info` model; frame layout and dispatch still feed common syscall/IRQ code through `entry-common.S`.
