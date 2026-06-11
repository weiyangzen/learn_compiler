# Research: sources/bpf-next/lib/math/int_pow.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/int_pow.c`
- Purpose: integer exponentiation helper using exponentiation by squaring.
- Important symbols/configuration: exported `u64 int_pow(u64 base, unsigned int exp)`.
- Dependencies: only basic integer types and export support.
- Integration role: reusable math primitive with minimal overhead.
- Risks/study notes: no overflow detection; semantics are plain modulo-`u64` multiplication.
