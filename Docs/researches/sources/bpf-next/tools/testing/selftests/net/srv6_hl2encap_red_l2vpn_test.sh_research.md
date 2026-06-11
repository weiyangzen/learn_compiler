# Research: sources/bpf-next/tools/testing/selftests/net/srv6_hl2encap_red_l2vpn_test.sh

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/srv6_hl2encap_red_l2vpn_test.sh`
- Purpose: tests SRv6 `H.L2Encaps.Red` for L2 VPN transport of IPv4/IPv6-carrying Ethernet frames between two hosts across SRv6 routers.
- Important symbols/config: `DUMMY_DEVNAME=dum0`, `RT2HS_DEVNAME=veth-hs`, `END_FUNC=000e`, `DX2_FUNC=00d2`, `MAC_PREFIX=00:00:00:c0:01`. `setup_decap()` installs `seg6local action End.DX2`.
- Core implementation: routers are configured with local `End` behaviors and decap `End.DX2`; `setup_l2vpn()` rewrites host/router MAC addresses to emulate L2 adjacency, installs neighbor entries, then programs IPv4 and IPv6 `l2encap.red` routes toward the remote host.
- Dependencies/integration: depends on `lib.sh` netns helpers and on `ip`, `ping`, `sysctl`, `grep`, dummy netdevice support, and iproute2 `l2encap.red` parsing.
- Risks/study notes: correctness depends on manual MAC/neighbor programming and on re-adding IPv6 addresses after MAC changes in `set_mac_address()`; `setup_l2vpn()` calls `setup_decap "${rtsrc}"`, which is easy to misread because decap happens on the router numerically matching the destination host ID in this topology.
