# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/sve_helpers.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/sve_helpers.h`
- Purpose/role: declarations for VL enumeration plus a small register accessor for `SVCR`.
- Key symbols/deps/risks: `VLS_USE_SVE`, `VLS_USE_SME`, externs for `vls[]`/`nvls`, `sve_fill_vls()`, and `get_svcr()`. Study note: this header bridges C tests to architectural state without depending on libc wrappers.
