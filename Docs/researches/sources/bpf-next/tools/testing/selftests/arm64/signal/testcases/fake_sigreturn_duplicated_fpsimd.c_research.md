# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_duplicated_fpsimd.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_duplicated_fpsimd.c`
- Purpose/role: negative sigframe test adding a second `FPSIMD_MAGIC` record to ensure duplicate mandatory contexts are rejected.
- Key symbols/deps/risks: allocates room for `struct fpsimd_context`, appends it, writes a terminator, asserts bad context, then invokes `fake_sigreturn()`. Integration relies on `validate_reserved()` also knowing FPSIMD must be unique.
