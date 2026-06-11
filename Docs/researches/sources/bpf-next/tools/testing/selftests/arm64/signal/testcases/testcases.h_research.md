# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/testcases.h`
- Purpose/role: shared macros and declarations for signal testcase authors, especially for manipulating reserved-record areas inside copied sigframes.
- Key symbols/deps/risks: context flags (`FPSIMD_CTX`, `ZA_CTX`, etc.), helper macros like `GET_SF_RESV_HEAD`, `ASSERT_GOOD_CONTEXT`, `ASSERT_BAD_CONTEXT`, `GET_RESV_NEXT_HEAD`, `write_terminator_record()`, and `struct fake_sigframe`. Study note: these macros codify sigframe layout knowledge and are used pervasively across testcases.
