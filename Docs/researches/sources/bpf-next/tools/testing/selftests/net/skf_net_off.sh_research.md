# Research: sources/bpf-next/tools/testing/selftests/net/skf_net_off.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/skf_net_off.sh`
- Purpose: namespace wrapper that provisions a TAP device and runs `skf_net_off` in three modes: no filter, filter on linear skb, and filter with NAPI fragments.
- Important symbols/configuration: creates random namespace, configures `tap1`, sets MAC and IPv6 peer address, disables GRO and IPv4 early demux, then invokes `./skf_net_off` with `-i`, `-f`, `-F`.
- Dependencies/integration: requires `ip`, `ethtool`, `sysctl`, TAP support, and the compiled binary.
- Risks/study notes: environment-sensitive because it mutates namespace-local kernel networking toggles and assumes TAP/TUN support; cleanup only deletes the namespace.
