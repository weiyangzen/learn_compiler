# Research: sources/bpf-next/kernel/kallsyms_selftest.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kallsyms_selftest.c`
- Purpose: boot-time/selftest-style validation and microbenchmarking for kallsyms functionality and compression efficiency.
- Important symbols/configuration: `struct test_stat`, `struct test_item`, symbol fixtures in `test_items[]`, compression analysis in `test_kallsyms_compression_ratio()`, correctness sweep in `test_kallsyms_basic_function()`, perf probes for `kallsyms_lookup_name()`, `kallsyms_on_each_symbol()`, and `kallsyms_on_each_match_symbol()`.
- Dependencies: public kallsyms APIs plus private tables from `kallsyms_internal.h`; kernel thread startup via `kthread_run_on_cpu`; scheduling waits until `SYSTEM_RUNNING`. `CONFIG_KALLSYMS_ALL` controls whether data symbols are tested.
- Integration role: validates that generated symbol tables and runtime lookup paths agree, and gives basic performance visibility.
- Risks: many checks are O(number of symbols) or worse, so this is deliberately diagnostic code rather than something reusable in fast paths. Correctness tests assume known fixture uniqueness and depend on symbol-table visibility rules.
- Study notes: `stub_name` is deliberately constructed to never match a real symbol and to approximate average symbol length, which is used to drive full-table traversal benchmarks.
