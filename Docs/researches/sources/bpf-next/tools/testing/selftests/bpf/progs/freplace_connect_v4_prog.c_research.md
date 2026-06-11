# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_connect_v4_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/freplace_connect_v4_prog.c`
Purpose: negative freplace test returning an invalid verdict range for `connect_v4_prog`. Its only logic is `new_connect_v4_prog()` returning `255`; integration is loader/verifier rejection of bad return semantics.
