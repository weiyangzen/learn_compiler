# Research: sources/binutils-gdb/gnulib/import/rawmemchr.c

Source group: `group-000425-adecbd823aec`
Grouped report: `Docs/researches/groups/group-000425-adecbd823aec_research.md`

## `sources/binutils-gdb/gnulib/import/rawmemchr.c`
Purpose: fallback `rawmemchr` that scans until a target byte is found, using aligned `uintptr_t` word scanning and a zero-byte test. Important symbols/config: `verify(UINTPTR_WIDTH == UCHAR_WIDTH * sizeof(longword))`, `<stdalign.h>` `alignof`, and the assumption that aligned over-read within a word is safe. Integration role: low-level string primitive when libc lacks `rawmemchr`; risks/study notes: semantics require that the byte exists somewhere reachable, so misuse can run indefinitely or over-read memory.
