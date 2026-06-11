# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_ips.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_ips.c`
Purpose: stack-id capture across attachment types. `kprobe_test`, `kprobe_multi_test`, `rawtp_test`, `fentry_test`, and `fexit_test` all write `stack_key` from `bpf_get_stackid()` with different skip counts, and `unused()` forces `CONFIG_UNWINDER_ORC` into BTF. Integration role is stack unwinder/skip-depth coverage across program types.
