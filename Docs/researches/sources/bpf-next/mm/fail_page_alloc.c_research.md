# Research: sources/bpf-next/mm/fail_page_alloc.c

Source group: `group-003997-2aa900ba817b`
Grouped report: `Docs/researches/groups/group-003997-2aa900ba817b_research.md`

## `sources/bpf-next/mm/fail_page_alloc.c`
Purpose: fault-injection hook for page allocator failures, configurable via boot parameter and optional debugfs.

Important symbols/configuration:
- Static `fail_page_alloc` holds `fault_attr`, `ignore_gfp_highmem`, `ignore_gfp_reclaim`, and `min_order`.
- `should_fail_alloc_page(gfp_t gfp_mask, unsigned int order)` is the exported decision point and is marked with `ALLOW_ERROR_INJECTION(..., TRUE)`.
- Boot param: `fail_page_alloc=...`.
- Debugfs knobs under `CONFIG_FAULT_INJECTION_DEBUG_FS`: `ignore-gfp-wait`, `ignore-gfp-highmem`, `min-order`.

Dependencies/integration:
- Uses generic fault-injection framework (`setup_fault_attr`, `should_fail_ex`, `fault_create_debugfs_attr`).
- Tied directly into page allocation call sites elsewhere via `should_fail_alloc_page()`.

Risks:
- Default filters skip reclaim and highmem cases, so test coverage is intentionally partial unless reconfigured.
- `1 << order` in `should_fail_ex()` weights failure cost by allocation order; very large orders implicitly alter failure accounting.

Study notes:
- This is policy glue, not allocator logic.
- Naming mismatch is visible: debugfs entry `"ignore-gfp-wait"` actually controls `ignore_gfp_reclaim`.
