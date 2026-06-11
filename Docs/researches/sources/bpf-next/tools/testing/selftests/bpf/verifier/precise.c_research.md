# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/precise.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/precise.c`
Purpose: targeted tests for verifier “precision marking” and state pruning, with verbose expected logs capturing backtracking/precision propagation across registers, stack spills, calls, and branches. Important symbols are `VERBOSE_ACCEPT`, `BPF_F_TEST_STATE_FREQ`, `mark_precise` log substrings, and helper-driven scenarios involving map lookups, probe reads, ringbuf reserve, and branch-pruning edge cases. Integration role: regression tests for one of the verifier’s hardest internal algorithms: when scalars must be tracked precisely to validate memory access or state equivalence. Risks/study notes: the main artifact is the verifier log, so any kernel-side wording/ordering change can affect tests even if runtime semantics stay stable.
