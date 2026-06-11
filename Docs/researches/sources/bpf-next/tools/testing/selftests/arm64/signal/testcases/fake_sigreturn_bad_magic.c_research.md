# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_magic.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_magic.c`
- Purpose/role: negative sigframe test inserting an unknown record magic and expecting kernel rejection via SIGSEGV on `rt_sigreturn`.
- Key symbols/deps/risks: fills `sf.uc` using `get_current_context()`, writes `KSFT_BAD_MAGIC` into spare reserved space, terminates the record list, then calls `fake_sigreturn()`. Integration role is to validate record-type parsing in kernel sigframe restore.
