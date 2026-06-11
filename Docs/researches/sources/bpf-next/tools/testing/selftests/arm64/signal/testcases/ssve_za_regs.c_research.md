# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_za_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_za_regs.c`
- Purpose/role: validates coexistence of streaming-SVE and ZA records when both are enabled.
- Key symbols/deps/risks: `setup_regs()` enables both SM and ZA; `do_one_sme_vl()` locates `SVE_MAGIC` and `ZA_MAGIC`, checks both VLs and the streaming flag, and verifies ZA register payload is all zeroes. Integration role is combined-context ABI coverage.
