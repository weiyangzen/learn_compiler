# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_vl.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sme_vl.c`
- Purpose/role: checks that `za_context.vl` in a signal frame matches `PR_SME_GET_VL`.
- Key symbols/deps/risks: `get_sme_vl()` caches current VL; `sme_vl()` grabs a real frame, locates `ZA_MAGIC`, and compares `za->vl`. Integration role is positive sigframe-content validation for SME.
