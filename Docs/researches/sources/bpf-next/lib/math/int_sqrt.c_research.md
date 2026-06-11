# Research: sources/bpf-next/lib/math/int_sqrt.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/int_sqrt.c`
- Purpose: integer square-root helpers returning `floor(sqrt(x))`.
- Important symbols/configuration: `int_sqrt(unsigned long)` implements shift-and-subtract; `int_sqrt64(u64)` exists only on platforms with `BITS_PER_LONG < 64`.
- Dependencies: `__fls`, `fls64`, limits, export support.
- Integration role: shared integer-root primitive; also used by prime testing code.
- Risks/study notes: architecture width changes which API is compiled; 32-bit builds rely on the separate `int_sqrt64()` path for true 64-bit inputs.
