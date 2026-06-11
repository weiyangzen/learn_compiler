# Research: sources/bpf-next/include/asm-generic/bitops/builtin-fls.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/builtin-fls.h`
- Purpose: builtin-backed `fls` implementation for 32-bit integers.
- Important symbols: inline `fls(unsigned int x)` using `__builtin_clz`.
- Dependencies/integration: returns 1-based bit position like standard `fls`.
- Risks/study notes: explicitly handles zero by returning 0 before calling the builtin.
