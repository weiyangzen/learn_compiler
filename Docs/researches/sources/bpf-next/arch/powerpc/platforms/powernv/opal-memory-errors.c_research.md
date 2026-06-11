# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-memory-errors.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-memory-errors.c`
- Purpose: receives asynchronous OPAL memory error messages and converts affected physical pages into Linux `memory_failure()` events.
- Important symbols/config: `opal_memory_err_event()`, `handle_memory_error_event()`, work item `mem_error_work`, list `opal_memory_err_list`, message type `OPAL_MSG_MEM_ERR`.
- Dependencies: OPAL message notifier chain, workqueue API, page-size iteration, `memory_failure()`.
- Integration role: notifier runs in atomic context, copies messages into a private queue, and defers page offlining/poisoning to process context.
- Risks: only handles `RESILIENCE` and `DYN_DALLOC` event types; queued messages can be dropped if `kzalloc(..., GFP_ATOMIC)` fails; repeated page-by-page `memory_failure()` may be expensive for large ranges.
- Study notes: initialization is guarded by `opal_mem_err_nb_init`, so registration happens once.
