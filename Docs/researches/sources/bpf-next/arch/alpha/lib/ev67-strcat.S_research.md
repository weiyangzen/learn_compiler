# Research: sources/bpf-next/arch/alpha/lib/ev67-strcat.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev67-strcat.S`
- Purpose: EV67 `strcat` that first finds the destination terminator, then jumps into `__stxcpy`.
- Important symbols/config: uses quadword zero-byte search with `cmpbge` and `cttz`; preserves original destination in `$0` for return.
- Dependencies/integration/risk: depends on `__stxcpy` internal ABI; comment explicitly notes the double traversal cost of reading source separately during append.
