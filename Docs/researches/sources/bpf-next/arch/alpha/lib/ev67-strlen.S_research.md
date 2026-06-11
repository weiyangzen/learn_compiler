# Research: sources/bpf-next/arch/alpha/lib/ev67-strlen.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev67-strlen.S`
- Purpose: EV67 `strlen`.
- Important symbols/config: aligned quadword scan with `cmpbge` for zero detection and `cttz` to locate the first zero byte.
- Dependencies/integration/risk: minimal but ABI-visible helper; assumes aligned overreads are acceptable only up to the containing quadword.
