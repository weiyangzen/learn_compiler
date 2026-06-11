# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect4_dropper.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect4_dropper.c`
Purpose: minimal cgroup/connect4 policy that rejects TCP connects to a configurable port. Important symbols are global `port`, verdict constants, and `connect_v4_dropper()`; it depends on `bpf_htons()` and `struct bpf_sock_addr`, integrates as a tiny attachable policy test, and is intentionally narrow, with risk mainly in host/network byte-order handling and only covering `SOCK_STREAM`.
