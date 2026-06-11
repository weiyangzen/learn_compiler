# Research: sources/binutils-gdb/gdb/features/i386/32bit-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-core.xml`
Purpose: XML source for 32-bit x86 core state. Important symbols/config: `i386_eflags`, integer/segment regs, x87 stack regs and control registers. Dependencies/integration: source for generation and remote target-description exchange. Risks/study: the presence of x87 state in the core feature is historical and affects numbering assumptions.
