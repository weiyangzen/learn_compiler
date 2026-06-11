# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_bounds.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_bounds.c`
- Purpose: focused verifier test for range propagation through `atomic_fetch_add`.
- Important symbols/config: initializes stack slot to known zero via `STX` instead of `ST_MEM`, performs `BPF_ADD | BPF_FETCH`, then uses the returned value in a back-edge check. `.result_unpriv = REJECT` expects unprivileged back-edge rejection.
- Dependencies/integration: harness-driven verifier case.
- Risks/study notes: the comment explains a subtle verifier implementation detail: storing immediate zero with `BPF_ST_MEM` does not set the same stack-slot type information as storing from a register.
