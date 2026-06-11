# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_uprobe_test.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/get_func_ip_uprobe_test.c`
Purpose: uprobe-offset-specific `bpf_get_func_ip()` validation. Important symbols are `uprobe_trigger_body`, `test1_result`, and `test1()` attached at `uprobe_trigger_body+1`; integration is a narrow offset-reporting regression test.
