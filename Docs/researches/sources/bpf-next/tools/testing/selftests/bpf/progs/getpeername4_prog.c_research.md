# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/getpeername4_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/getpeername4_prog.c`
Purpose: simple cgroup/getpeername4 rewrite test. Important symbols are rewrite IP/port constants and `getpeername_v4_prog()` setting `ctx->user_ip4`/`ctx->user_port`; integration is helperless address-rewrite coverage.
