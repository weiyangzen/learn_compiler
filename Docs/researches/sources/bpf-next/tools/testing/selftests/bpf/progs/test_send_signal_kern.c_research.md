# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_send_signal_kern.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_send_signal_kern.c`
Signal helper test covering `bpf_send_signal`, `bpf_send_signal_thread`, and `bpf_send_signal_task` via both current-task and looked-up target-task modes. Important globals are `sig`, `pid`, `status`, `signal_thread`, and `target_pid`, plus ksyms `bpf_task_from_pid()` and `bpf_task_release()`. It integrates as helper availability and delivery-path coverage across tracepoint and perf-event contexts.
