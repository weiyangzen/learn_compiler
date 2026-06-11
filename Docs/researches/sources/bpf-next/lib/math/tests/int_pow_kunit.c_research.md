# Research: sources/bpf-next/lib/math/tests/int_pow_kunit.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/tests/int_pow_kunit.c`
- Purpose: parameterized KUnit tests for `int_pow()`.
- Important symbols/configuration: cases cover exponent zero/one, zero/one bases, ordinary powers, and large results up to `2^63`.
- Dependencies: KUnit and `<linux/math.h>`.
- Integration role: straightforward regression coverage for exponentiation-by-squaring behavior.
- Risks/study notes: no overflow assertions beyond chosen examples.
