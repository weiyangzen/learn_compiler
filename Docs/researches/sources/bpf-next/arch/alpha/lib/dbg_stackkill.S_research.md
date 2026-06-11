# Research: sources/bpf-next/arch/alpha/lib/dbg_stackkill.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/dbg_stackkill.S`
- Purpose: `_mcount` variant that poisons unused kernel stack with `0xdeadbeefdeadbeef`.
- Important symbols/config: computes current stack base via `STACK_SIZE`, then stores the poison pattern up to the current SP.
- Dependencies/integration/risk: used to expose uninitialized stack use; destructive by design and must not be confused with production-safe instrumentation.
