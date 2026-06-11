# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.h

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tcp_custom_syncookie.h`
- Purpose/integration: local support header for the custom syncookie test, providing swap helpers, unaligned accessors, and checksum routines copied/adapted from kernel code.
- Key symbols/deps/risks: `swap`, `swap_array`, `get_unaligned_be16/be32`, `csum_fold`, `csum_tcpudp_magic`, `csum_ipv6_magic`. It is ABI-relevant because the BPF program reimplements checksum math in user-visible object code rather than calling kernel helpers.
