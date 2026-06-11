# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_multi.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockopt_multi.c`
- Purpose: validates ordering/composition of multiple cgroup sockopt programs attached at parent and child cgroup levels for both get and set paths.
- Important symbols: `run_getsockopt_test()` checks parent-after-child rewriting and failure propagation; `run_setsockopt_test()` verifies cumulative `+0x10` mutations from both cgroups.
- Dependencies: `sockopt_multi.skel.h`, `cgroup_helpers.h`, standard `setsockopt/getsockopt`, and `sysconf(_SC_PAGESIZE)` propagated into BSS.
- Integration role: creates `/parent` and `/parent/child` cgroups, attaches different BPF programs to each, and exercises a single IPv4 TCP socket while the process is in the child cgroup.
- Risks/study notes: the test assumes cgroup traversal order and rewrite semantics remain stable; it does not isolate sockets per phase, so state is carried forward intentionally; failures are checked mainly through observed final `IP_TOS`.
