# Research: sources/bpf-next/arch/arm/mach-highbank/smc.S

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/smc.S`
- Purpose: assembly shim for one-argument Highbank secure monitor calls.
- Important symbols: `highbank_smc1`, calling convention `fn` in `r0`, `arg` in `r1`, SMC number moved to `r12`.
- Dependencies/integration/risk: used by secure L2 controller writes; preserves many registers manually, so ABI mismatches would be hard to debug.
