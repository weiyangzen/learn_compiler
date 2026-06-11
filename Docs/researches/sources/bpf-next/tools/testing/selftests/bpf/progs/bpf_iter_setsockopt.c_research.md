# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt.c`
`iter/tcp` program that finds selected IPv6 listening/established sockets and flips their congestion control from `"bpf_cubic"` to configurable `dctcp_cc`, optionally returning early on random retries. Depends on `bpf_skc_to_tcp_sock`, getsockopt/setsockopt helpers, and global port selectors; main risk is test-specific socket matching logic.
