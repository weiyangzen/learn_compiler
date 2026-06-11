# Research: sources/bpf-next/lib/math/gcd.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/gcd.c`
- Purpose: greatest-common-divisor helper for `unsigned long`.
- Important symbols/configuration: exported `gcd()` chooses between a binary GCD implementation and an alternate even/odd normalization path; `DEFINE_STATIC_KEY_TRUE(efficient_ffs_key)` plus `CONFIG_CPU_NO_EFFICIENT_FFS` gate the fast `__ffs`-based algorithm.
- Dependencies: static branches, bit operations, and `swap()`.
- Integration role: base arithmetic primitive used directly and by `lcm.c`.
- Risks/study notes: runtime behavior depends on static-branch state and architecture config; edge handling for zero inputs is explicit and worth noting for callers.
