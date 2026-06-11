# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sleepable_tracepoints.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sleepable_tracepoints.c`
Sleepable tracepoint attachment matrix covering `tp_btf.s`, `raw_tp.s`, classic `tp.s`, aliases, and a test-run raw tracepoint case. Important symbols are `target_pid`, `prog_triggered`, `err`, `copied_byte`, `copy_getcwd_arg()`, and the use of `bpf_copy_from_user()` plus `bpf_task_pt_regs()`. It integrates as validation that only faultable tracepoints accept sleepable programs and that argument decoding works across tracepoint flavors.
