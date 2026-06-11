# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/nested_acquire.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/nested_acquire.c`
Purpose: validate nested acquire/release kfuncs on different embedded-field offsets. `test_nested_acquire_nonzero` passes `&sk->sk_write_queue`; `test_nested_acquire_zero` passes `&sk->__sk_common`; both release with `bpf_kfunc_nested_release_test()`. Dependency is the test kmod kfunc header; risk is entirely verifier/kfunc-contract oriented, with no runtime assertions beyond successful load/execute.
