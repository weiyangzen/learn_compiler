# Research: sources/bpf-next/tools/testing/selftests/net/udpgro.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgro.sh`
- Purpose: functional shell tests for UDP GRO/GSO receive behavior, including plain GRO, NAT corner cases, and multiple receiving sockets.
- Important symbols/config: `cfg_veth`, `run_one`, `run_one_nat`, `run_one_2sock`, `run_test`, `run_nat_test`, `run_2sock_test`.
- Dependencies/integration: `lib.sh`, `udpgso_bench_rx`, `udpgso_bench_tx`, `iptables`/`ip6tables`, `ethtool`, `in_netns.sh`.
- Risks/study notes: sender/receiver arg splitting via literal `rx` separator is brittle; test success depends on port-listen synchronization and iptables NAT behavior.
