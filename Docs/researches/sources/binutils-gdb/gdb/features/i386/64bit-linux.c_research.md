# Research: sources/binutils-gdb/gdb/features/i386/64bit-linux.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-linux.c`
Purpose: generated builder for Linux-specific 64-bit x86 addition `orig_rax`. Important symbols/config: `regnum = 57`, register `orig_rax`. Dependencies/integration: supplements AMD64 core state for Linux syscall-stop semantics. Risks/study: tiny but protocol-sensitive because the regnum must match ptrace layout.
