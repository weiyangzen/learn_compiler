# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/getsockname_unix_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/getsockname_unix_prog.c`
Purpose: UNIX-domain getsockname path rewrite/validation test. Important symbols are `SERVUN_REWRITE_ADDRESS` and `getsockname_unix_prog()`; dependencies and risks mirror the UNIX getpeername/connect tests, especially exact `uaddrlen` calculation.
