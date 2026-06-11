# Research: sources/bpf-next/arch/alpha/lib/ev6-copy_user.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev6-copy_user.S`
- Purpose: EV6-tuned `__copy_user`.
- Important symbols/config: preserves generic semantics (exception-aware source/dest access, byte count in `$0`) but uses different loop shapes for small copies, aligned quad copies, misaligned streams, and byte tails.
- Dependencies/integration/risk: selected by config through the Makefile; semantics must remain identical to the generic usercopy path, so the main study point is matching fault/partial-copy behavior despite extensive scheduling changes.
