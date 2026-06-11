# Research: sources/binutils-gdb/gdb/features/i386/64bit-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-core.c`
Purpose: generated builder for 64-bit x86 core integer/segment/x87 state. Important symbols/config: `i386_eflags`, GPRs `rax`-`r15`, `rip`, segment regs, x87 stack/control state. Dependencies/integration: base AMD64 register description before Linux/SSE/AVX extras are appended. Risks/study: mixes 64-bit integer state with legacy 80-bit x87 state, reflecting protocol continuity rather than a modernized split.
