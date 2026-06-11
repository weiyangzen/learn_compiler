# Research: sources/bpf-next/arch/alpha/lib/dbg_stackcheck.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/dbg_stackcheck.S`
- Purpose: `_mcount` variant that detects kernel stack overflow.
- Important symbols/config: compares stack pointer with `TASK_SIZE($8)` and intentionally faults on violation.
- Dependencies/integration/risk: debugging aid only; behavior is deliberately fatal and assumes `asm-offsets.h` constants match runtime layout.
