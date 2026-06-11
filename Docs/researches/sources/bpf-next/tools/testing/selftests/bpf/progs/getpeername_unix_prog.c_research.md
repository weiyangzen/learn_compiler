# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/getpeername_unix_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/getpeername_unix_prog.c`
Purpose: UNIX-domain getpeername path rewrite/validation test. Important symbols are `SERVUN_REWRITE_ADDRESS` and `getpeername_unix_prog()` using kernel-context cast plus `bpf_sock_addr_set_sun_path()` and memcmp validation; integration mirrors `connect_unix_prog.c` but for peername queries.
