# Research: sources/bpf-next/lib/math/Makefile

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/Makefile`
- Purpose: build manifest for the math helper library directory.
- Important symbols/configuration: unconditional core objects are `div64.o`, `gcd.o`, `lcm.o`, `int_log.o`, `int_pow.o`, `int_sqrt.o`, `reciprocal_div.o`; optional objects map to `CONFIG_CORDIC`, `CONFIG_POLYNOMIAL`, `CONFIG_PRIME_NUMBERS`, `CONFIG_RATIONAL`.
- Integration role: also wires in dedicated test modules (`test_div64.o`, `test_mul_u64_u64_div_u64.o`) and descends into `tests/` for KUnit coverage.
- Risks/study notes: the directory mixes production helpers, loadable self-tests, and KUnit tests; ABI/export consumers may depend on whether helpers are built-in versus modular.
