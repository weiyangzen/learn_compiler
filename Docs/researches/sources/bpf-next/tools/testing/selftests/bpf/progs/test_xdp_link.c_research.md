# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_link.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_link.c`
- Purpose/integration: minimal object containing both XDP and TC programs for link API tests.
- Key symbols/deps/risks: `xdp_handler()` and `tc_handler()` both just return `0`; the point is mixed-program-type presence in one object.
