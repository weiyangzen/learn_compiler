# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_rtt.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tcp_rtt.c`
- Purpose: validates a cgroup sockops BPF program that stores RTT-related TCP socket fields in socket local storage.
- Important symbols: `tcp_rtt_storage` mirrors expected map contents; `wait_for_ack()` polls `TCP_INFO.tcpi_unacked`; `verify_sk()` checks counters plus nonzero `mrtt_us` and `srtt`; `run_test()` attaches `_sockops`, connects, sends one byte, and verifies state after SYN-ACK and first payload ACK.
- Dependencies: `tcp_rtt.skel.h`, `cgroup_helpers.h`, `network_helpers.h`, `BPF_CGROUP_SOCK_OPS`.
- Integration role: lightweight end-to-end proof that sockops callbacks can snapshot transport metrics into a BPF socket storage map and that values evolve across connection phases.
- Risks: uses timing/polling (`usleep(10)` retries) and assumes loopback ACKs arrive quickly; only basic nonzero checks are used for RTT fields.
- Study notes: the visible coverage is intentionally narrow: handshake event count, delivery counters, retransmit counters, and RTT fields, not absolute RTT calibration.
