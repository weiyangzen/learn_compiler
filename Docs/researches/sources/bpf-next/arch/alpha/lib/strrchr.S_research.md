# Research: sources/bpf-next/arch/alpha/lib/strrchr.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/strrchr.S`
- Purpose: generic `strrchr`.
- Important symbols/config: tracks last matched quadword/mask across the scan, masks matches after the terminating NUL, and binary-searches the highest remaining set bit.
- Dependencies/integration/risk: more control-flow-heavy than `strchr`; correctness depends on preserving the last pre-terminator match only.
