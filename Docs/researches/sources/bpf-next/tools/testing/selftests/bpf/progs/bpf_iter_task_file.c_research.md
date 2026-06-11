# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_file.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_file.c`
`iter/task_file` printer that counts files for a target TGID, tracks unique TGIDs, and emits one line per task/file/FD. Integration role is basic task-file iteration semantics plus per-iteration state retention.
