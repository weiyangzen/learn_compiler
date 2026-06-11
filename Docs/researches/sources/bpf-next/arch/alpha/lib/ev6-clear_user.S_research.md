# Research: sources/bpf-next/arch/alpha/lib/ev6-clear_user.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev6-clear_user.S`
- Purpose: EV6-tuned `__clear_user` with detailed pipeline-aware scheduling and `wh64` for large ranges.
- Important symbols/config: keeps exception fixups via `EX`, aligns destination, uses a large unrolled 64-byte clear loop, and carefully updates remaining count after completed stores.
- Dependencies/integration/risk: same semantic role as generic `clear_user`, but much more scheduling-sensitive; comments make the invariants explicit and are part of the implementation’s safety story.
