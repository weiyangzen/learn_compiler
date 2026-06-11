# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt_multispec.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt_multispec.c`
- Purpose/integration: companion object linked with `test_usdt.c` to prove `usdt.bpf.h` can be included in multiple source files in one final object.
- Key symbols/deps/risks: reuses external `my_pid`, defines `usdt_100_called`/`usdt_100_sum`, and attaches to `usdt_100`; it is mainly a link/include hygiene test.
