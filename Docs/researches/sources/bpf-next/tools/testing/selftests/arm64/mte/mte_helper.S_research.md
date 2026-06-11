# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/mte_helper.S

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/mte_helper.S`
- Purpose/role: arm64 MTE assembly primitives for inserting tags, storing/clearing allocation tags over a range, and manipulating `PSTATE.TCO`.
- Key symbols/deps/risks: uses `irg`, `gmi`, `ldg`, `stg`, `stzg`, `msr tco`, `mrs tco`; C code calls these via `mte_common_util.h`. Risk/study note: these routines assume aligned ranges and active CPU support, so higher-level validation must reject unaligned pointers first.
