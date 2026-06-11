# Research: sources/bpftrace/tests/testprogs/complex_struct.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/complex_struct.c`
Purpose: fixture with mixed pointer, char array, integer array, and 64-bit array fields. Important symbols: `struct Foo`, `func(struct Foo*)`, heap allocation plus `memcpy` into pointed buffer. Integration role: stresses struct member reading across scalar and aggregate field types.
