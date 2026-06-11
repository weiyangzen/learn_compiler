# Research: sources/bpf-next/arch/alpha/lib/strlen.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/strlen.S`
- Purpose: generic `strlen`.
- Important symbols/config: aligned quadword scan with `cmpbge` for zero detection and a binary-search fallback to locate the byte offset.
- Dependencies/integration/risk: simpler than the EV67 variant but functionally similar; exported helper relied on by many string paths.
