# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3t.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3t.c`
- Purpose/role: template instantiation for invalid return to `EL3t`.
- Key symbols/deps/risks: same generated control flow as sibling mode files; only the programmed `PSR_MODE_EL3t` differs. Role is coverage completeness for reserved privileged modes.
