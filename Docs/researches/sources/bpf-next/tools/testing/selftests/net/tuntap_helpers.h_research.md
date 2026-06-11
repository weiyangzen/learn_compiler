# Research: sources/bpf-next/tools/testing/selftests/net/tuntap_helpers.h

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tuntap_helpers.h`
- Purpose: shared inline helper layer for tuntap selftests, covering YNL netlink ops and packet/header construction.
- Important symbols/config: `ip_addr_add`, `ip_neigh_add`, `ip_route_get`, `ip_link_add/del`; packet builders `build_eth`, `build_ipv4_header`, `build_ipv6_header`, `build_geneve_header`, `build_udp_packet`, `build_virtio_net_hdr_v1_hash_tunnel`.
- Dependencies/integration: pulls in generated YNL headers (`rt-route-user.h`, `rt-addr-user.h`, `rt-neigh-user.h`, `rt-link-user.h`) plus `ynl.h`; consumed directly by `tun.c`.
- Risks/study notes: checksum logic assumes simple headers and pseudoheader layout; Geneve support is minimal fixed 8-byte header; external `if_nametoindex()` is declared but defined elsewhere/toolchain-provided.
