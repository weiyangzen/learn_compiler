# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_za.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_za.c`
- Purpose/role: verifies that accessing ZA without enabling it generates SIGILL.
- Key symbols/deps/risks: trigger emits raw `ZERO ZA`; handler just treats SIGILL as success. Study note: unlike some SME tests, this one does not require explicit feature gating in the descriptor beyond runtime execution behavior.
