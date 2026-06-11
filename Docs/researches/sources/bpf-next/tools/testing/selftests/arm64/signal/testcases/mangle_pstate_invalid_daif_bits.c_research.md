# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_daif_bits.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/mangle_pstate_invalid_daif_bits.c`
- Purpose/role: negative test that sets illegal DAIF mask bits in the saved `pstate`.
- Key symbols/deps/risks: ORs `PSR_D_BIT | PSR_A_BIT | PSR_I_BIT | PSR_F_BIT` into the handler-provided context, then relies on kernel restore rejection. Integration is identical to other PSTATE-mangling cases but isolates interrupt-mask validation.
