# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_no_sm.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_no_sm.c`
- Purpose/role: confirms SME instructions trap with SIGILL when streaming mode is not enabled.
- Key symbols/deps/risks: trigger emits raw `SMSTART ZA` plus `ADDHA` instruction sequence; testcase requires `FEAT_SME` and treats SIGILL as success. Study note: the feature requirement exists because the instruction bytes themselves must decode on the CPU.
