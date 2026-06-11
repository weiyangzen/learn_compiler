# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_no_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/za_no_regs.c`
- Purpose/role: validates ZA context shape when ZA is disabled: record present, VL correct, but no register payload.
- Key symbols/deps/risks: iterates supported SME VLs, captures a frame without enabling ZA, expects `head->size == ZA_SIG_REGS_OFFSET`. Integration role is negative payload/positive header coverage for ZA ABI.
