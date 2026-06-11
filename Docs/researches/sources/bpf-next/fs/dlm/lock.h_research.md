# Research: sources/bpf-next/fs/dlm/lock.h

Source group: `group-003560-5ce17c3cb1c8`
Grouped report: `Docs/researches/groups/group-003560-5ce17c3cb1c8_research.md`

## `sources/bpf-next/fs/dlm/lock.h`
- Purpose: exported internal interface for the lock engine and a few tiny helpers.
- Important symbols: publishes receive entrypoints (`dlm_receive_buffer`, `dlm_receive_message_saved`), recovery helpers, debug injection hooks, user-lock APIs, rsb/lkb ref helpers, and inline `is_master()`, `lock_rsb()`, `unlock_rsb()`.
- Dependencies: assumes `dlm_internal.h` types; acts as the bridge header for other DLM units that need lock/recovery services.
- Integration role: consolidates the callable surface of `lock.c`, which is otherwise too large to reason about from symbol names alone.
- Risks: signatures must stay consistent with debugfs callers; the `dlm_debug_add_lkb()` prototype matches `lock.c`, so the apparent bug is in the caller, not the interface.
- Study notes: `is_master()` is defined in terms of `res_nodeid == 0`, not `res_master_nodeid == our_nodeid`; that reflects the “odd” encoding described in `dlm_internal.h`.
