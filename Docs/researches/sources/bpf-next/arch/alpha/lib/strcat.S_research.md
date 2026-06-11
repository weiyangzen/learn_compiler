# Research: sources/bpf-next/arch/alpha/lib/strcat.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/strcat.S`
- Purpose: generic `strcat`.
- Important symbols/config: scans for destination NUL using quadword compares and a small bit-search, then branches to `__stxcpy`.
- Dependencies/integration/risk: shares correctness with `__stxcpy`; unlike EV67 version, the final-byte search avoids `cttz` and uses conditional moves for broader CPU support.
