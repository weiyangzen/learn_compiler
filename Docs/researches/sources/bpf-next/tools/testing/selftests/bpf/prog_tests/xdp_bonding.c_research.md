# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bonding.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_bonding.c`
- Purpose: extensive functional and regression coverage for XDP on bonding devices: master/slave attach rules, distribution behavior, feature propagation, redirect corner cases, nested bonds, and xmit-policy compatibility.
- Important symbols/config: `struct skeletons` caches three loaded skeletons and active links; `bonding_setup()` builds bonded veth topologies and conditionally attaches dummy/XDP_TX programs; multiple focused helpers test packet distribution, redirect-multi devmap behavior, attach rejection rules, feature queries, and a no-`UP` round-robin redirect crash regression.
- Dependencies/integration: relies on network namespace control, raw AF_PACKET traffic generation, `xdp_dummy`, `xdp_tx`, and `xdp_redirect_multi_kern` skeletons, plus bond driver mode/xmit policy enums from kernel headers.
- Risks/study notes: this is highly environment-sensitive and stateful; many checks assume veth/bond feature flags, rx counters from `/proc/net/dev`, and successful restoration of the root netns. It is also a good map of kernel/user ABI around bond XDP constraints.
