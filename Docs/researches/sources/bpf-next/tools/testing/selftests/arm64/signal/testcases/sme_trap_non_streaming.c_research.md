# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_non_streaming.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_trap_non_streaming.c`
- Purpose/role: checks that a non-streaming-compatible instruction traps while in streaming mode.
- Key symbols/deps/risks: trigger enters SM, executes `cnt v0.16b, v0.16b`, then exits SM; `feats_incompatible = FEAT_SME_FA64` excludes CPUs where FA64 changes legality. Integration role is instruction-compatibility validation, not frame inspection.
