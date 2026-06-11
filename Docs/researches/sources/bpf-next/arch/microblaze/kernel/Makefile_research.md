# Research: sources/bpf-next/arch/microblaze/kernel/Makefile

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/Makefile`
Core kernel build list for the architecture, plus tracing exclusions and optional objects for modules, stacktrace, ftrace, and KGDB. It defines the integration map of nearly every source in this subset; study note: `vmlinux.lds` is always built, and `entry.o` is explicitly appended after other core objects.
