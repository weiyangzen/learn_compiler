# Research: sources/bpf-next/drivers/dpll/zl3073x/ref.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/ref.h`
Purpose: reference-state structure and inline helpers for frequency, sync mode/pair, enablement, and monitor status. Important symbols: `struct zl3073x_ref`, `zl3073x_ref_freq_get/set()`, `zl3073x_ref_sync_mode_get/set()`, `zl3073x_ref_is_diff()`, `zl3073x_ref_is_status_ok()`. Integration/risk: higher layers treat these helpers as authoritative hardware semantics; note that frequency is represented as base*mult*ratio and not stored directly.
