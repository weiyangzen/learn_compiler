# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/Makefile

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/Makefile`
- Build manifest for SH-4: reuses SH-3 `entry.o`, `ex.o`, and optional `swsusp.o`, then adds SH-4-specific probe/common/FPU/SQ/perf/setup pieces. It also suppresses generic `clock-sh4.o` for SH4A builds.
- Study note: this file documents that plain SH-4 shares low-level trap entry with SH-3 while diverging in higher-level setup and clock code.
