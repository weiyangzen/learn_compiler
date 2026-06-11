# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/test_signals.h`
- Purpose/role: defines the `tdescr` contract and feature flags used by the signal selftest framework.
- Key symbols/deps/risks: feature bits (`FEAT_SVE`, `FEAT_SME`, `FEAT_GCS`, etc.), `get_regval` macro, and large `struct tdescr` covering required/incompatible features, expected signals, lifecycle hooks, saved/live contexts, and result state. Study note: the first `token` field is intentionally ABI-visible to `signals.S`.
