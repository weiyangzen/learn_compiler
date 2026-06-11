# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_mod_bounds.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div_mod_bounds.c`
- Purpose: exhaustive verifier range-tracking tests for signed/unsigned div/mod with constant and zero divisors, including overflow corners.
- Important symbols/config: many `__msg` assertions on verifier log for `udiv*`, `sdiv*`, `umod*`, `smod*` across 32/64-bit widths and dividend sign regimes; uses `INT_MIN` and `LLONG_MIN`.
- Dependencies/integration: depends on helper-generated unknown scalars from `bpf_get_prandom_u32`/`bpf_ktime_get_ns`.
- Risks/study notes: this file is about abstract interpretation precision, not numerical correctness alone. Each test constrains inputs, performs the op, then uses impossible branches to ensure the verifier computed the advertised post-state.
