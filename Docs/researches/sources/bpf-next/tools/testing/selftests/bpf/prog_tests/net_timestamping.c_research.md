# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/net_timestamping.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/net_timestamping.c`
- Purpose: validates BPF-assisted socket timestamping and coexistence with userspace `SO_TIMESTAMPING` on IPv4/IPv6 TCP sockets.
- Important symbols/config: parses `MSG_ERRQUEUE` control messages in `test_recv_errmsg_cmsg()`, checks timestamp ordering and `tskey` progression via `validate_key()`/`validate_timestamp()`, and asserts BPF `.bss` counters (`nr_active`, `nr_snd`, `nr_sched`, `nr_txsw`, `nr_ack`).
- Dependencies/integration: uses `net_timestamping.skel.h`, cgroup attach, netns setup, `SO_TIMESTAMPING` options (`TX_SCHED`, `TX_SOFTWARE`, `TX_ACK`), and loopback TCP traffic.
- Risks/study notes: combines kernel-generated ancillary data parsing with BPF-side counters; the timestamp-key progression logic is worth studying if learning socket timestamp errqueue layout.
