# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_regs.c`
- Purpose/role: validates ZA context shape and zeroed payload when ZA is enabled.
- Key symbols/deps/risks: `setup_za_regs()` enables ZA; `do_one_sme_vl()` checks `ZA_MAGIC`, size via `ZA_SIG_CONTEXT_SIZE()`, zero-filled register storage, and that `SVCR` ends clear after context capture. Study note: this is the positive counterpart to `za_no_regs.c`.
