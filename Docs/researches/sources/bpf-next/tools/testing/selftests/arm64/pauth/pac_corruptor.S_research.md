# Research: sources/bpf-next/tools/testing/selftests/arm64/pauth/pac_corruptor.S

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/pauth/pac_corruptor.S`
- Purpose/role: minimal assembly reproducer that signs LR with `paciasp`, flips one PAC bit, then authenticates/returns to force failure.
- Key symbols/deps/risks: `eor lr, lr, #1 << 53` is the deliberate corruption; called by `pac.c` to validate SIGSEGV/SIGILL delivery. Study note: the test depends on top-byte-ignore assumptions described in comments.
