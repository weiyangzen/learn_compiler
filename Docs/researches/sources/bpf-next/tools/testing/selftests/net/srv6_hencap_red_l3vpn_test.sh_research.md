# Research: sources/bpf-next/tools/testing/selftests/net/srv6_hencap_red_l3vpn_test.sh

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_hencap_red_l3vpn_test.sh`
- Purpose: validates SRv6 `H.Encaps.Red` behavior for IPv4/IPv6 L3 VPNs, including multi-hop End/End.DT46 paths, host isolation between VPNs, and optional per-route tunnel source (`tunsrc`) behavior.
- Important symbols/config: `END_FUNC=000e`, `DT46_FUNC=0d46`, `LOCALSID_TABLE_ID=90`, `VRF_TID=100`, `HAS_TUNSRC=false`. `setup_rt_local_sids()` installs local `End` and `End.DT46` behaviors; `__setup_rt_policy()` emits `encap seg6 mode encap.red`.
- Core implementation: creates four-router/four-host topology, then programs directional policies for hs1/hs2 dual-stack VPN and hs3/hs4 IPv6-only VPN. `check_tunsrc_support()` probes both `ip route` syntax and `ip6tables` raw-table availability before enabling tunsrc-specific validation.
- Dependencies/integration: sources `lib.sh`; relies on `ip`, `ping`, `sysctl`, `grep`, optional `ip6tables`, and kernel support for VRF plus `encap.red`. Raw-table rules on decap routers are used as the verification mechanism for tunnel source selection.
- Risks/study notes: `HAS_TUNSRC` gates meaningful extra coverage, so behavior differs by runtime environment; `create_router()` here defers sysctl configuration to `setup_rt_networking()`, unlike some sibling tests; isolation assertions are behavioral only and do not inspect packet headers directly.
