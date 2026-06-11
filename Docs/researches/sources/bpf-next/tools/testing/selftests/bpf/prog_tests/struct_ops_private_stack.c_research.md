# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/struct_ops_private_stack.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/struct_ops_private_stack.c`
- Purpose: tests private stack handling for struct_ops programs, including successful execution, expected load failure, and recursion behavior.
- Important symbols: arch gating to x86_64/aarch64/powerpc64; `test_private_stack()`/`test_private_stack_recur()` attach struct_ops and trigger module reads; `test_private_stack_fail()` expects load rejection.
- Dependencies: `struct_ops_private_stack*.skel.h`, `trigger_module_test_read()`, and struct_ops attach API.
- Integration role: runtime and verifier coverage for private-stack support in struct_ops call paths.
- Risks/study notes: platform-restricted; values asserted in BSS (`val_i`, `val_j`) are opaque unless paired with BPF code.
