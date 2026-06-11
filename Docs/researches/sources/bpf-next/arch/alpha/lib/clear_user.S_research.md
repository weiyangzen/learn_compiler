# Research: sources/bpf-next/arch/alpha/lib/clear_user.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/clear_user.S`
- Purpose: generic `__clear_user` that zeroes user memory while recovering from faults via `__ex_table`.
- Important symbols/config: `EX(...)` macro records exception fixups to `$exception`; handles misaligned head, aligned quad loop, and tail masking; return register `$0` tracks bytes left uncleared.
- Dependencies/integration/risk: ABI-sensitive usercopy primitive; correctness depends on exception-table encoding and the invariant that `$0` is decremented only after successful stores.
