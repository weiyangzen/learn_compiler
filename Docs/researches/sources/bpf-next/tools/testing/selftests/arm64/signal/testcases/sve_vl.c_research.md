# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sve_vl.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/sve_vl.c`
- Purpose/role: checks that a signal frame’s SVE VL matches `PR_SVE_GET_VL`.
- Key symbols/deps/risks: `get_sve_vl()` caches current VL; `sve_vl()` captures a frame, locates `SVE_MAGIC`, and compares `sve->vl`. This is the SVE counterpart of `sme_vl.c`.
