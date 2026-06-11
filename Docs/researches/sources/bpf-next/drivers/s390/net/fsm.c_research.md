# Research: sources/bpf-next/drivers/s390/net/fsm.c

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/fsm.c`
- Purpose: generic finite-state-machine helper library reused by the CTCM driver.
- Important symbols: `init_fsm()` allocates an `fsm_instance`, its metadata, and a state/event jump matrix from a template of `fsm_node` entries; `kfree_fsm()` frees the instance and internals; `fsm_settimer()`, `fsm_addtimer()`, `fsm_deltimer()`, and `fsm_modtimer()` wrap kernel timers and emit FSM events on expiry; `fsm_getstate_str()` returns current state names.
- Dependencies: paired with inline dispatch helpers in `fsm.h`; uses kernel timers, atomics, and slab allocation; exported with `EXPORT_SYMBOL`.
- Integration role: every CTCM device, channel, and MPC group FSM instance is constructed through this file; timer expiry feeds directly into the same event-dispatch mechanism used by interrupts and callers.
- Risks: jump-table indexing depends entirely on correct enum ranges and template values from callers; timer helpers reinitialize timer structs on each add/modify, so misuse by callers could replace pending state unexpectedly.
- Study notes: this is deliberately small. Most behavior lives in callers’ `fsm_node` tables and action functions, not here.
