# Research: sources/bpf-next/arch/s390/lib/find.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/find.c`
- Purpose: implements inverted-bit-order bit scanning helpers for s390’s MSB0-oriented bit numbering.
- Important symbols: `find_first_bit_inv()` and `find_next_bit_inv()`, both exported.
- Dependencies: generic bitops/compiler helpers; uses `__fls()` and architecture-specific numbering convention.
- Integration role: supports subsystems that want hardware-natural bitmap semantics rather than LSB0 indexing.
- Risks: easy to misuse if callers assume generic Linux bit numbering; the `^ (BITS_PER_LONG - 1)` transform is the key semantic inversion.
- Study notes: comments explain the numbering model clearly; read them before using the functions.
