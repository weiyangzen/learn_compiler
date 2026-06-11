# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2h.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el2h.c`
- Purpose/role: template instantiation for invalid return to `EL2h`.
- Key symbols/deps/risks: uses shared handler logic from the template to clear `PSR_MODE_MASK` then force `PSR_MODE_EL2h`. Study note: these files collectively test exception-level escalation rejection.
