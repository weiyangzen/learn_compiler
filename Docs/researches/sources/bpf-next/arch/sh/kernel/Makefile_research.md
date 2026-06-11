# Research: sources/bpf-next/arch/sh/kernel/Makefile

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/Makefile`
Top-level SH kernel-object build list. It selects core arch objects, conditionally adds subsystems like vsyscall/SMP/modules/kexec/ftrace/perf/dma-coherent/hw_breakpoint, and always builds `vmlinux.lds`; study it to understand which source files are architecture core versus config-gated.
