# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/dev_cgroup.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/dev_cgroup.c`
Purpose: cgroup device-access policy sample that only permits `/dev/null` and `/dev/urandom`. Key logic is in `bpf_prog1()`, decoding `ctx->access_type`, optional `DEBUG` tracing, and checking major/minor/type; integration is a classic cgroup/dev selftest, with risks limited to hard-coded device numbers and debug-only formatting logic.
