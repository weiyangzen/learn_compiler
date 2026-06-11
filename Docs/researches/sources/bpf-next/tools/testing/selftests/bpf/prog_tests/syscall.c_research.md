# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/syscall.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/syscall.c`
- Purpose: tests BPF programs that themselves invoke BPF syscalls via helper support during `bpf_prog_test_run`.
- Important symbols: `struct args` is passed as `ctx_in`; `test_syscall_load_prog()` expects the BPF program to create a map/prog/BTF, write verifier log output, and populate a map entry; `test_syscall_update_outer_map()` is a simpler success-path check.
- Dependencies: `syscall.skel.h`, libbpf test-run context passing, map/prog lookup APIs.
- Integration role: validates kernel support for BPF-invoked syscall operations rather than standard tracing or networking hooks.
- Risks/study notes: resource cleanup depends on BPF side populating valid fds into `ctx`; verifier-log assertion only checks that it starts with `"processed"`.
