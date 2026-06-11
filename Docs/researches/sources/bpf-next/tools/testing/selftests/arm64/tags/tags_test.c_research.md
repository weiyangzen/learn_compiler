# Research: sources/bpf-next/tools/testing/selftests/arm64/tags/tags_test.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/tags/tags_test.c`
- Purpose/role: verifies that a syscall (`uname`) accepts a tagged userspace pointer when tagged-address ABI is enabled.
- Key symbols/deps/risks: `SHIFT_TAG`/`SET_TAG` craft a top-byte tag; test conditionally enables `PR_TAGGED_ADDR_ENABLE`, tags the `malloc`ed `struct utsname *`, then expects `uname(ptr)` to succeed. Study note: this is a TBI/tagged-address ABI smoke test, not an MTE test.
