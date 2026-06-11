# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_fsession_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_fsession_test.c`
Purpose: `fsession`-specific `bpf_get_func_ip()` validation on entry and exit. Important symbols are `test1_entry_result`, `test1_exit_result`, and `test1()` comparing `bpf_get_func_ip(ctx)` to `&bpf_fentry_test1`; integration is minimal but specific to session tracing.
