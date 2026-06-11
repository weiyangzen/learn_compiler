# Research: sources/bpf-next/tools/testing/selftests/net/tun.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tun.c`
- Purpose: C kselftest for TUN/TAP queue lifecycle and virtio-net UDP tunnel GSO/GRO behavior over Geneve.
- Important symbols/config: `tun_alloc/open/attach/detach/delete`, `geneve_create`, `udp_socket_open`, `build_gso_packet_into_tun`, `parse_udp_tunnel_vnet_packet`; fixtures `tun` and `tun_vnet_udptnl`; large `TUN_VNET_UDPTNL_VARIANT_ADD` matrix covers 4in4/6in4/4in6/6in6 and edge sizes.
- Dependencies/integration: uses `kselftest_harness.h`, `tuntap_helpers.h`, `/dev/net/tun`, socket ioctls, YNL-backed netlink helpers, Geneve device creation, and virtio tunnel headers.
- Risks/study notes: packet parser assumes fixed Geneve header/no options; string copies into `ifr_name` rely on bounded caller buffers; XFAIL entries document known failing size cases and are part of expected behavior.
