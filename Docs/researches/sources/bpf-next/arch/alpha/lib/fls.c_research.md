# Research: sources/bpf-next/arch/alpha/lib/fls.c

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/fls.c`
- Purpose: exports a 256-byte lookup table used for fast find-last-set style operations.
- Important symbols/config: `__flsm1_tab` stores `fls(x)-1` with `0 -> 0`.
- Dependencies/integration/risk: pure data dependency for bitops; note the deliberate nonstandard zero encoding documented in the comment.
