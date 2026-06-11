# Research: sources/bpf-next/tools/testing/selftests/net/l2_tos_ttl_inherit.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/l2_tos_ttl_inherit.sh`
- Purpose: matrix test for whether L2-carrying tunnels (`gretap`, `vxlan`, `geneve`, over IPv4 or IPv6) correctly inherit or fix outer TOS/TTL from inner payload traffic.
- Important symbols/configuration:
  - Parameters under test: tunnel `type`, outer IP version, inner payload type (`4`, `6`, `other`/ARP), `tos_ttl` mode (`inherit` or random fixed), and optional VLAN-on-top.
  - `setup()` builds two namespaces, configures the selected tunnel type, sets random expected TOS/TTL, optionally adds VLAN interfaces, and assigns inner addresses.
  - `verify()` runs `ping`, captures one outer packet with `tcpdump`, and extracts `tos`/`ttl` or `class`/`hlim` fields for comparison.
- Dependencies/integration:
  - Requires root and `tcpdump`; no `lib.sh`.
  - Dynamically `modprobe`s `gre`, `vxlan`, `geneve` and skips unavailable types by not entering their loops.
- Risks/notes:
  - Packet filters and byte offsets are heavily hand-computed per tunnel/outer/inner/VLAN combination; maintenance risk is high.
  - For ARP inner traffic under inherit mode, the expected values are reset to `0x00` / `64`, encoding the expectation that non-IP payload cannot contribute inheritable values.
  - Good study target for practical encapsulation offset reasoning and tunnel-device CLI syntax.
