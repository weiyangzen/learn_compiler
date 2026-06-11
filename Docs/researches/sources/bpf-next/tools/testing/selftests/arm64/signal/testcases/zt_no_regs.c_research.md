# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_no_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/zt_no_regs.c`
- Purpose/role: ensures ZT context is absent when ZA is disabled.
- Key symbols/deps/risks: `zt_no_regs_run()` simply grabs context and asserts `get_header(..., ZT_MAGIC, ...) == NULL`; requires `FEAT_SME2`. Integration role is straightforward absence testing for a newer sigframe record type.
