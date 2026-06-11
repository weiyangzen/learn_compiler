# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_prog.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sysctl_prog.c`
- Purpose/integration: baseline sysctl parser using fully unrolled loops and the real `net/ipv4/tcp_mem` name.
- Key symbols/deps/risks: smaller fixed `tcp_mem[3]`, `MAX_ULONG_STR_LEN=0xF`, `MAX_VALUE_STR_LEN=0x40`, and fully unrolled loops. This is the straightforward comparison point for the larger loop stress variants.
