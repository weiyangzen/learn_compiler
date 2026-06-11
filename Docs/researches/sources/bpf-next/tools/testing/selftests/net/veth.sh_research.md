# Research: sources/bpf-next/tools/testing/selftests/net/veth.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/veth.sh`
- Purpose: selftests for veth feature flags, GRO/TSO aggregation behavior, channel configuration, XDP interactions, and optional stress.
- Important symbols/config: `chk_gro_flag`, `chk_tso_flag`, `chk_channels`, `chk_gro`, `do_stress`; uses temp `nstat` history file to count receive aggregation.
- Dependencies/integration: `xdp_dummy.bpf.o`, `ethtool`, `nstat`, `udpgso_bench_rx/tx`, network namespaces.
- Risks/study notes: many tests are timing-sensitive and stateful; stress mode is intentionally aggressive and CPU-count dependent; success often hinges on offload semantics rather than packet contents.
