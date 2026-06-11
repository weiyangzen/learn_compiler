# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_regs.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/ssve_regs.c`
- Purpose/role: validates streaming-SVE (`SVE_MAGIC` with `SVE_SIG_FLAG_SM`) signal records across supported SME VLs.
- Key symbols/deps/risks: `sme_get_vls()` enumerates VLs; `setup_ssve_regs()` enters streaming mode; `do_one_sme_vl()` sets VL, captures context, checks header size/flag/VL, and confirms `SVCR` is clear after context capture. Study note: this is one of the more precise positive ABI tests.
