# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/genpool.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/genpool.c`
- Purpose: lockless allocation and queueing of `mce_hw_err` records suitable for MCE/NMI context.
- Important symbols: `mce_gen_pool_add()`, `mce_gen_pool_process()`, `mce_gen_pool_prepare_records()`, `mce_gen_pool_init()`, `is_duplicate_mce_record()`, and the `LLIST_HEAD(mce_event_llist)`.
- Dependencies/config: uses `gen_pool`, lockless linked lists, `filter_mce()`, and the decoder notifier chain.
- Integration role: decouples record capture in fragile contexts from later decoding/printing in workqueue context; `core.c` queues to it and schedules processing.
- Risks/study notes: fixed-capacity pool scales with CPU count but can still fill under storms, triggering rate-limited warnings and record loss; duplicate suppression is only done in panic preparation, not during normal processing.
