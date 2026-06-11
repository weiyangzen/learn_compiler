# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_global_func.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_global_func.c`
Purpose: freplace test where replacement calls a separate global function with ctx argument. Important symbols are `test_ctx_global_func()` and `new_test_pkt_access()`; integration is about global-function retention/callability inside replacement programs.
