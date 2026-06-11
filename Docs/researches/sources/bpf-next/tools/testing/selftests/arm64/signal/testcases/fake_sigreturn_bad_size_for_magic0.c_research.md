# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size_for_magic0.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_bad_size_for_magic0.c`
- Purpose/role: validates that the terminator record must have zero size, not just zero magic.
- Key symbols/deps/risks: creates a single record with `magic = 0` and `size = HDR_SZ`, marks the context bad, and calls `fake_sigreturn()`. This isolates a specific terminator invariant in reserved-record walking.
