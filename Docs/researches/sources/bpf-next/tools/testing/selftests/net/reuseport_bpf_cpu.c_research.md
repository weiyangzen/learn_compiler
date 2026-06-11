# Research: sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_cpu.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_cpu.c`
- Purpose and role: SO_REUSEPORT CBPF test that routes traffic by `SKF_AD_CPU`, verifying loopback packets arrive on the socket indexed by the sending CPU.
- Important symbols and dependencies: per-CPU receiver group, `attach_bpf()` classic filter returning CPU id, `send_from_cpu()` using `sched_setaffinity()`, and `receive_on_cpu()` matching the winning socket index to the CPU id. Covers IPv4/IPv6 and UDP/TCP.
- Risks and study notes: assumes loopback receive CPU matches sending CPU, so scheduler/CPU-topology oddities would matter. This is a topology-sensitive test, not just a socket API test.
