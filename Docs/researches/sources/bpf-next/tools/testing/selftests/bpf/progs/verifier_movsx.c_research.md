# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_movsx.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_movsx.c`
Architecture- and clang-gated tests for `MOVSX` sign-extension instructions in both 32-bit and 64-bit forms, with range-check and var-off scenarios. Important symbols are the `mov32sx_*` and `mov64sx_*` programs, plus negative tests like sign-extending `r10` and the unsigned-range cases that depend on precise signedness propagation. Integration role is verifier and backend support coverage for v4 sign-extension instructions; study notes are that some unprivileged expected xlated output depends on speculation hardening.
