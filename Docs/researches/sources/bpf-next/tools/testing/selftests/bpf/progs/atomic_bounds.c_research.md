# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/atomic_bounds.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/atomic_bounds.c`
- Purpose: verifier/optimization test that atomic fetch-add results preserve enough constant knowledge for dead-loop elimination/bounds reasoning.
- Important symbols/config: feature-gated `skip_tests`; `sub` fentry program performs `b = __sync_fetch_and_add(&a, 1)` with `a` initialized to 0, then loops `while (b)` even though `b` should be known-zero.
- Dependencies/integration: attaches to `bpf_fentry_test1` and uses the `BPF_PROG` macro from `bpf_tracing.h`.
- Risks/study notes: the core study question is in the comment: whether the verifier can deduce `b == 0` after the atomic operation.
