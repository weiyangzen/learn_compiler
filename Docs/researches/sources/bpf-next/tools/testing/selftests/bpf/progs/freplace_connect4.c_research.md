# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_connect4.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_connect4.c`
Purpose: simple freplace implementation of `do_bind()` for connect4 tests. Important symbols are `new_do_bind()` and a zero-initialized `sockaddr_in`; integration is replacement-hook signature coverage, with notable study point that it ignores bind result and always returns `0`.
