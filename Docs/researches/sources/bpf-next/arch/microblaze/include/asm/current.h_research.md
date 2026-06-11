# Research: sources/bpf-next/arch/microblaze/include/asm/current.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/current.h`
Purpose: reserves register `r31` for the current task pointer. It defines `CURRENT_TASK`, declares `register struct task_struct *current asm("r31");`, and aliases `get_current()` to that register variable; build flags must match this contract.
