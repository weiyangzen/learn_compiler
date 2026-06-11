# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/modify_return.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/modify_return.c`
Purpose: positive sequencing tests for `fentry`, `fmod_ret`, and `fexit` on two different target function signatures. Globals track call order and whether `fexit` observes either the original callee return or the modified return supplied by `fmod_ret`, gated by `test_pid`. Integration role: this is the main behavioral reference for BPF modify-return tracing.
