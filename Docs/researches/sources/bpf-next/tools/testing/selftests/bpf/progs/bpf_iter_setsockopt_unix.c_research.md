# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt_unix.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt_unix.c`
`iter/unix` program that identifies a specific autobound abstract UNIX socket by `sun_path`, then runs a table of `SO_SNDBUF` set/get test cases and records observed values. Integration role is UNIX-socket getsockopt/setsockopt iterator coverage; risk lies in address matching and the expectation that all cases are supported in order.
