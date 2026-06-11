# Research: sources/bpf-next/lib/math/reciprocal_div.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/reciprocal_div.c`
- Purpose: precompute reciprocal-multiply parameters for replacing divisions by a constant divisor.
- Important symbols/configuration: exported `reciprocal_value(u32 d)` returns legacy `struct reciprocal_value`; `reciprocal_value_adv(u32 d, u8 prec)` returns richer `struct reciprocal_value_adv` including `is_wide_m`.
- Dependencies: `fls`, `do_div`, warnings, min/max helpers, public reciprocal-div header.
- Integration role: setup side of fast reciprocal-division call sites elsewhere in the kernel.
- Risks/study notes: `reciprocal_value_adv()` explicitly warns when `ceil(log2(d)) == 32`; callers must avoid unsupported divisors described in the public header.
