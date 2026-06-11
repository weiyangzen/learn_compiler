# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ptr_untrusted.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ptr_untrusted.c`
Sleepable LSM test for `bpf_copy_from_user()` from an untrusted pointer inside `union bpf_attr`. On `BPF_RAW_TRACEPOINT_OPEN`, it copies the user-supplied tracepoint name into `tp_name`. Integration-wise it validates pointer trust modeling for user-originated LSM arguments.
