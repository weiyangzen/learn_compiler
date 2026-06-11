# Research: sources/bpf-next/mm/page_owner.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_owner.c`
- **Purpose:** Tracks allocation/free provenance for pages using `page_ext`, stack depot handles, timestamps, task identity, and debugfs reporting.
- **Important symbols/config:** Boot-time `early_param("page_owner", ...)` enables the feature; `page_owner_ops` registers per-page extension storage; `__set_page_owner()`, `__reset_page_owner()`, `__split_page_owner()`, `__folio_copy_owner()`, and `__folio_set_owner_migrate_reason()` update metadata through allocation, free, split, and migration; debugfs exposes `page_owner` and `page_owner_stacks/*`.
- **Dependencies:** Uses `page_ext`, `stack_depot`, static keys, debugfs, seq_file, migrate reason tables, memcg inspection, and local clock timestamps.
- **Integration role:** Acts as MM debug instrumentation for leak/fragmentation/root-cause analysis, and also contributes to mixed-migratetype accounting via `pagetypeinfo_showmixedcount_print()`.
- **Risks:** Reads are intentionally racy outside the zone lock and may miss concurrent alloc/free transitions; early allocated pages are tagged with a synthetic `early_handle` and excluded from normal refcount decrement rules; stack list growth depends on `kmalloc` with spinning allowed.
- **Study notes:** There are two related views: per-page sequential export (`read_page_owner()`) and aggregated per-stack export (`show_stacks`, `show_handles`). The stack-record refcount is counting base pages attributed to that allocation stack.
