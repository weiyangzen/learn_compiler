# Research: sources/bpf-next/include/linux/unwind_deferred_types.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/unwind_deferred_types.h`
Purpose: type definitions for deferred user unwind bookkeeping. Key symbols are `struct unwind_cache`, `union unwind_task_id` with CPU/counter packing, `struct unwind_task_info`, callback typedef `unwind_callback_t`, and `struct unwind_work`. Integration role is supporting asynchronous stacktrace capture keyed by a task-entry lifetime ID. Study note: the comments document the ID-generation contract and why IDs are never zero; this is central to correlating deferred traces safely.
