# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_loop2.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_loop2.c`
- Purpose/integration: variant of the previous sysctl loop test, using a `noinline` matcher and smaller loop count to vary verifier/codegen shape.
- Key symbols/deps/risks: `TCP_MEM_LOOPS=20`, longer `tcp_mem_name`, `is_tcp_mem()` marked `noinline`, same parsing pattern. Functionally similar but targeted at different verifier/compiler paths.
