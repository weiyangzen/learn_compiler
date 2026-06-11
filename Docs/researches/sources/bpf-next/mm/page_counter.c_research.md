# Research: sources/bpf-next/mm/page_counter.c

Source group: `group-004013-a61a5a544070`
Grouped report: `Docs/researches/groups/group-004013-a61a5a544070_research.md`

## `sources/bpf-next/mm/page_counter.c`

Purpose: lockless hierarchical page accounting and limits, primarily for cgroup-style memory accounting with optional protection semantics.

Important symbols/configuration:
- Core counters are updated through `page_counter_charge`, `page_counter_try_charge`, `page_counter_uncharge`, and `page_counter_cancel`.
- Limit mutation is serialized by caller via `page_counter_set_max`; it uses `xchg()` plus reread/retry to stay coherent with concurrent speculative charging.
- Protection support is gated by `protection_support` and propagated through `propagate_protected_usage`.
- `page_counter_set_min` and `page_counter_set_low` update configured protected budgets; effective protected usage rolls into parent `children_min_usage` and `children_low_usage`.
- Watermarks `local_watermark` and `watermark` are updated opportunistically on charge.
- `page_counter_memparse` parses human-readable limits with `"max"` support and clamps to `PAGE_COUNTER_MAX`.
- `page_counter_calculate_protection` and `effective_protection` are built only when `CONFIG_MEMCG` or `CONFIG_CGROUP_DMEM` is enabled.

Dependencies/integration:
- Depends on `struct page_counter` hierarchy semantics from `linux/page_counter.h`, atomic ops, scheduler reschedule points, and page-size conversions.
- Designed for callers that serialize configuration updates but allow concurrent charge/uncharge on hot paths.
- Protection calculations are explicitly tied to parent/child tree state and sibling protected usage aggregates.

Risks:
- Accounting is intentionally approximate in watermarks and `failcnt`; readers should not treat them as exact.
- `page_counter_try_charge` speculatively increments then rolls back on limit breach; small temporary overshoot/race effects are expected by design.
- Effective protection is stateful and top-down only; calling `page_counter_calculate_protection` out of traversal order can produce stale or misleading results.
- Underflow protection in `page_counter_cancel` warns and forcibly resets usage to zero, masking follow-on corruption but signaling broken callers.

Study notes:
- Separate three concerns: raw hierarchical usage accounting, hard max enforcement, and min/low protection propagation.
- `effective_protection()` encodes the key reclaim policy: overcommit distributes by utilized protection, undercommit allows unused parent budget to float by unprotected usage when recursive protection is enabled.
