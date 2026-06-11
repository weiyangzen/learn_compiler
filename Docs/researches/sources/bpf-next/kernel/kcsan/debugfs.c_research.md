# Research: sources/bpf-next/kernel/kcsan/debugfs.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/debugfs.c`
- Purpose: debugfs control/inspection surface for KCSAN enablement, counters, report filtering, and a runtime microbenchmark.
- Important symbols/configuration: `kcsan_counters[]` with `counter_names[]`; `report_filterlist` plus `kcsan_skip_report_debugfs()`; debugfs write commands `"on"`, `"off"`, `"microbench=<iters>"`, `"whitelist"`, `"blacklist"`, and `"!func"` insertion.
- Dependencies: `kallsyms_lookup_name()` and `kallsyms_lookup_size_offset()` for symbol-based filtering; seq_file/debugfs infrastructure; `sort()`/`bsearch()` for filter lookups.
- Integration role: operator/debugging interface for inspecting runtime behavior and suppressing or narrowing reports by function symbol.
- Risks: filterlist resizing occurs outside the raw spinlock and is revalidated inside; correctness depends on that retry logic. Filtering is function-start based, so offsets within a function are collapsed.
- Study notes: the filterlist semantics are inverted by `whitelist`: successful lookup means “allowed”, so the helper flips the boolean before returning “skip report”.
