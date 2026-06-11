# Research: sources/bpf-next/tools/testing/selftests/net/udpgro_bench.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgro_bench.sh`
- Purpose: benchmark wrapper for UDP/TCP over veth with XDP attached, comparing plain GSO and GRO-enabled receive paths.
- Important symbols/config: `BPF_FILE=lib/xdp_dummy.bpf.o`, `run_one`, `run_udp`, `run_tcp`, `run_all`.
- Dependencies/integration: `udpgso_bench_rx`, `udpgso_bench_tx`, peer netns veth setup, XDP attach via `ip link set ... xdp`.
- Risks/study notes: `run_all`’s IPv6 TCP branch mistakenly reuses `ipv4_args`; receiver args inherit `-4` by substring match on TX args, so family propagation is implicit.
