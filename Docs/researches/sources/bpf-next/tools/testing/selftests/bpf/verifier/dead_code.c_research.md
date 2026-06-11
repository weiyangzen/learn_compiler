# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/dead_code.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/dead_code.c`
- Purpose: verifier dead-code elimination and reachability tests, including dead code around subprograms.
- Important symbols/config: cases place unreachable blocks at start/middle/end, inside/around called functions, and verify zero-extension/liveness remains correct through dead branches.
- Dependencies/integration: harness fragment with some unprivileged-mode call restrictions.
- Risks/study notes: useful for understanding that verifier acceptance is based on reachable code paths, but subprog boundaries still matter for structural validation.
