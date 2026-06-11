# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size.c`
- Purpose/role: negative sigframe test that forges an oversized record so parsing overruns `__reserved`.
- Key symbols/deps/risks: uses `get_starting_head()` to find writable space, emits an `ESR_MAGIC` record, then inflates `head->size` past the available aligned space before `fake_sigreturn()`. Study note: comments tie the expected failure directly to kernel `valid_user_regs()`/sigframe parsing rules.
