# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2t.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2t.c`
- Purpose/role: template instantiation for invalid return to `EL2t`.
- Key symbols/deps/risks: identical framework semantics to the other mode tests; only the target bits differ. Integration is through standalone binary generation by the signal Makefile.
