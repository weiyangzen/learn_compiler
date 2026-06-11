# Research: sources/bpf-next/arch/alpha/lib/ev67-strrchr.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev67-strrchr.S`
- Purpose: EV67 `strrchr`.
- Important symbols/config: maintains last seen match address/mask while scanning quadwords; on end-of-string it masks matches after the first NUL and uses `ctlz`/bit arithmetic to recover the final byte offset.
- Dependencies/integration/risk: last-match tracking across blocks is more complex than `strchr`; edge cases are “no match” and matches in the same quadword as the terminator.
