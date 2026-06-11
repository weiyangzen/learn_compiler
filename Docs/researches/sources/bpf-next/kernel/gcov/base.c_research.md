# Research: sources/bpf-next/kernel/gcov/base.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/gcov/base.c`
- Purpose: common gcov runtime bookkeeping: global profiling registry synchronization, event replay/enablement, binary number serialization helpers, and module-unload cleanup.
- Important symbols/config: global `gcov_events_enabled`, mutex `gcov_lock`, event switch `gcov_enable_events()`, serialization helpers `store_gcov_u32()` / `store_gcov_u64()`, and module notifier `gcov_module_notifier()` with `gcov_init()` under `CONFIG_MODULES`.
- Dependencies: `gcov.h` APIs such as `gcov_info_next()`, `gcov_event()`, `gcov_info_within_module()`, `gcov_info_unlink()`, plus module notifier infrastructure and scheduler `cond_resched()`.
- Integration role: provides the shared registry/event layer used by the gcov profiling subsystem. Module unload support prunes profiling records and optionally emits removal events.
- Risks: registry walking and unlinking are mutex-protected, but event timing matters; `gcov_enable_events()` explicitly replays prior registrations because some consumers may not be ready early in boot/module load.
- Study notes: this file is small but central to lifecycle semantics. Focus on when events are emitted (`GCOV_ADD` replay on enable, `GCOV_REMOVE` on module unload) and on the gcov binary-format helpers, which are endian/native-layout sensitive by design.
