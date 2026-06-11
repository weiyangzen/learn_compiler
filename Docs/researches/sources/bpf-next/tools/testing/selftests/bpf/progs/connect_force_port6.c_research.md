# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect_force_port6.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect_force_port6.c`
Purpose: IPv6 version of forced bind plus service/backend address translation across connect and name-query hooks. Important symbols mirror the IPv4 file: global `port`, `service_mapping`, `struct svc_addr`, and hooks `connect6()`, `getsockname6()`, `getpeername6()`; integration depends on socket storage preserving original `user_ip6[]`/`user_port`, and risks are similar state-coupling issues plus manual 128-bit address field handling.
