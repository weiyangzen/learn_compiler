# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3h.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_mode_el3h.c`
- Purpose/role: template instantiation for invalid return to `EL3h`.
- Key symbols/deps/risks: leverages common `SIGUSR1` trigger plus SIGSEGV expectation from the macro-generated `tde`. Study note: tests secure-monitor mode escalation rejection from userland.
