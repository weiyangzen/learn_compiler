# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/uprobe_multi.c`
Purpose: functional coverage for multi-uprobes, multi-uretprobes, sleepable multi-uprobes, attach cookies, PID filtering, and USDT coexistence. Important symbols: function-address globals, result counters, PID filters, cookie flag `test_cookie`, `user_ptr`, helper `uprobe_multi_check()`, probe programs across `uprobe.multi`, `uretprobe.multi`, `*.s`, and `usdt`. Dependencies/integration: uses `bpf_get_func_ip()`, `bpf_get_attach_cookie()`, `bpf_copy_from_user()`, and USDT headers. Risks/study: result routing depends on both probed function address and optional cookie value; sleepable variants additionally validate user memory copy.
