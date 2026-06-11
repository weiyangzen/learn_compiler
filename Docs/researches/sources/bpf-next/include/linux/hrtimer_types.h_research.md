# Research: sources/bpf-next/include/linux/hrtimer_types.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hrtimer_types.h`
- Purpose: core hrtimer object type definitions.
- Important symbols: `enum hrtimer_restart` and `struct hrtimer` containing timerqueue node, base pointer, queue/relative/soft/hard/lazy state bits, soft expiry, and private callback pointer.
- Dependencies/integration: depends on basic timerqueue types and is used by all higher hrtimer APIs.
- Risks: callback pointer is marked `__private`, indicating direct access is discouraged; flags encode execution semantics and are consumed deeply by the timer core.
- Study notes: this is the minimal object model; compare with `hrtimer_defs.h` for where timers live.
