# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fpmr_siginfo.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fpmr_siginfo.c`
- Purpose/role: validates whether `FPMR_MAGIC` is present in signal frames exactly when hardware exposes `HWCAP2_FPMR`, and whether the captured register value matches the live register.
- Key symbols/deps/risks: `get_fpmr()` reads `S3_3_C4_C4_2`; `fpmr_present()` compares auxv capability with `get_header(..., FPMR_MAGIC, ...)`. Integration role is feature-conditioned sigframe inspection.
