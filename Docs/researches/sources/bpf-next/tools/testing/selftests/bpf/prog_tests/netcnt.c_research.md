# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netcnt.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netcnt.c`
- Purpose: tests cgroup-local and percpu network byte/packet accounting under IPv6 ping load.
- Important symbols/config: attaches `bpf_nextcnt` to a cgroup, pings `::1` 10,000 times, reads both shared `netcnt` and `percpu_netcnt`, and checks aggregate packets/bytes with an allowance for per-CPU cached packets bounded by `MAX_PERCPU_PACKETS`.
- Dependencies/integration: uses `netcnt_prog.skel.h`, `netcnt_common.h`, cgroups, and a shell `ping` command.
- Risks/study notes: aggregation logic intentionally tolerates in-flight per-CPU cache; useful example of validating approximate-but-bounded accounting semantics.
