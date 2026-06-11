# Research: sources/binutils-gdb/gold/testsuite/icf_safe_pie_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_safe_pie_test.sh`
Purpose: checks `--icf=safe` under `-pie`. It combines `check_nofold`, `check_fold`, and `arch_specific_safe_fold` to allow architecture-dependent folding of `kept_func_1`/`kept_func_2`, require folded ctor/dtor sections, and keep `kept_func_3` distinct; integration is map-file plus nm/readelf-style output analysis. Risk/study: architecture gating is string-based and therefore brittle.
