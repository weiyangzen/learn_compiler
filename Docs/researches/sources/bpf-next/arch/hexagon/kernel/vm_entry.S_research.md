# Research: sources/bpf-next/arch/hexagon/kernel/vm_entry.S

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/vm_entry.S`
Purpose: event entry/exit path between the Hexagon VM and Linux C handlers. Key items: `save_pt_regs()`/`restore_pt_regs()` macros differ for pre-v4 vs v4+ arch state, `vm_event_entry(CHandler)` constructs a full `pt_regs`, updates `thread_info->regs`, dispatches to C, checks `do_work_pending()` for user returns, restores guest registers, and executes `VMRTE`; entry points are `_K_enter_genex/_interrupt/_trap0/_machcheck/_debug`; `ret_from_fork` also lives here. Dependencies/integration: this is the core ABI glue for traps, IRQs, scheduling, and signal return. Risks/study: extremely layout-sensitive; comments repeatedly note VM spec version differences and register assumptions.
