# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sve_change_vl.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_sve_change_vl.c`
- Purpose/role: SVE analogue of the SME VL-mutation test, expecting SIGSEGV if userland edits `sve_context.vl`.
- Key symbols/deps/risks: `sve_get_vls()` gathers multiple VLs; `fake_sigreturn_sve_change_vl()` locates `SVE_MAGIC`, requires no register payload, rewrites `sve->vl`, then `fake_sigreturn()`. Study note: bare-header requirement avoids conflating unsupported VL changes with payload-size mismatches.
