# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf_write_check.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ksyms_btf_write_check.c`
Write-protection negative tests for kernel memory obtained from `bpf_per_cpu_ptr()`/`bpf_this_cpu_ptr()`. `handler1` writes directly; `handler2` passes the pointer into `write_active()` which writes conditionally. Integration role is verifier enforcement that typed kernel memory from these helpers is read-only.
