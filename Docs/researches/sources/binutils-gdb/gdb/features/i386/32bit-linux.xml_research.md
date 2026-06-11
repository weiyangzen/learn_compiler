# Research: sources/binutils-gdb/gdb/features/i386/32bit-linux.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-linux.xml`
Purpose: XML source for Linux-specific 32-bit x86 register additions. Important symbols/config: `orig_eax`, TLS GDT vector type and three system registers. Dependencies/integration: authoritative source for the generated Linux extension. Risks/study: this is OS-specific, not architecture-generic; do not mix with non-Linux core descriptions without checking numbering.
