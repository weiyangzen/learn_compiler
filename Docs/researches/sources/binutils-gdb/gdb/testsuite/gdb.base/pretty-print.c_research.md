# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/pretty-print.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/pretty-print.c`
Purpose: structure/union/bitfield pretty-printer fixture, especially for anonymous aggregates and endianness-stable bit patterns. Key symbols: `struct s1_t` with nested anonymous structs/unions and bitfields, initialized global `s1` using `.four = -1` and `.six = 15`; `struct s2_t` with anonymous embedded struct fields and initialized global `s2`. Dependencies/integration: standalone C99 designated-initializer source. Risks/study notes: anonymous members and overlapping bitfields are the important debug-info cases; the comment about all-ones patterns explains how the test avoids endianness-specific expectations.
