# Research: sources/bpf-next/include/linux/async.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/async.h`
- Purpose: asynchronous work scheduling API aimed at boot-time and device-init parallelism.
- Important symbols: `async_cookie_t`, `async_func_t`, `struct async_domain`, domain declaration macros `ASYNC_DOMAIN` / `_EXCLUSIVE`, scheduling helpers (`async_schedule*`), synchronization APIs (`async_synchronize_*`), `current_is_async()`, `async_init()`.
- Dependencies/integration: depends on lists, NUMA, and devices; supports global or per-domain tracking.
- Risks/study notes: exclusive domains do not participate in global `async_synchronize_full()`, which is easy to miss. Device variants use NUMA locality via `dev_to_node()`.
