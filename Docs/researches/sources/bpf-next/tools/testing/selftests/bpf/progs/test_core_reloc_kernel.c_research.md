# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_kernel.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_kernel.c`
Kernel-facing CO-RE test that reads live `task_struct` data from `bpf_get_current_task()` and validates nested `group_leader` traversals plus string reads. Important pieces are the local `task_struct` mirror, `core_reloc_kernel_output`, variadic `BPF_CORE_READ()`, `BPF_CORE_READ_STR_INTO()`, and `bpf_core_type_matches(struct task_struct___local)`, guarded by Clang builtin/version checks. It integrates as a real-kernel CO-RE smoke test; study the compiler gate and `data.my_pid_tgid` filter, and note the risk that behavior intentionally depends on compiler support and current kernel BTF.
