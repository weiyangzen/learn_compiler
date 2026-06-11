# Research: sources/bpf-next/mm/page_reporting.h

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_reporting.h`
- **Purpose:** Header-side fast-path interface for free-page reporting.
- **Important symbols/config:** Under `CONFIG_PAGE_REPORTING`, it declares `page_reporting_enabled`, `page_reporting_order`, `__page_reporting_notify()`, `page_reported()`, and inline `page_reporting_notify_free(order)`.
- **Dependencies:** Tied to the static key exported by `page_reporting.c`, `PageReported`, and callers in the free-page hot path.
- **Integration role:** Keeps the allocator fast path cheap: if the static key is off or the freed order is below `page_reporting_order`, no further work is done.
- **Risks:** Behavior is compile-time stubbed out when `CONFIG_PAGE_REPORTING` is disabled, so callers must treat it as advisory only.
- **Study notes:** `page_reporting_notify_free()` is designed specifically for `__free_one_page()` style sites, screening before scheduling asynchronous reporting.
