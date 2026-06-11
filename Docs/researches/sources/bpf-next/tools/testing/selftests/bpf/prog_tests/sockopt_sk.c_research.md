# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_sk.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_sk.c`
- Purpose: broader cgroup sockopt test around socket-typed context access, kernel interception, large optvals, user-buffer edge cases, and protocol-specific options including netlink and raw TCP sockets.
- Important symbols: `getsetsockopt()` is a serialized scenario list covering bypass, `EPERM`, custom options, page-boundary restrictions, rewrites of `SO_SNDBUF`, TCP CC string extension, zerocopy receive validation, and `optval=NULL`.
- Dependencies: `sockopt_sk.skel.h`, `cgroup_helpers.h`, TCP/netlink headers, page-size-aware allocations, and a cgroup-attached `_setsockopt/_getsockopt` pair from the skeleton.
- Integration role: userspace acceptance test for richer BPF logic than the raw-instruction table in `sockopt.c`; it validates that BPF-controlled socket operations behave sensibly across multiple protocol families.
- Risks/study notes: mixes many unrelated scenarios in one function, so one early failure suppresses later coverage; expected values like `0x55AA*2` are tightly coupled to unseen BPF logic; raw socket/TCP_SAVED_SYN case is specifically testing interception before kernel validation.
