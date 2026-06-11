# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/netlink.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/netlink.c`
- Purpose: minimal rtnetlink helper library for creating veth/VRF devices, assigning addresses, adding routes, and bringing links up.
- Important symbols/config: `MAX_PAYLOAD=2048`, reusable helpers `rtattr_pack()`, `rtattr_begin()/end()`, and request builders `__add_veth`, `__ip_addr_add`, `__ip_route_add`, `__add_vrf`, `__link_set_up`.
- Core implementation: manually constructs rtnetlink messages and checks `NLMSG_ERROR` replies. Public wrappers open/close a route netlink socket per operation and expose simple APIs matching `aolib.h`.
- Dependencies/integration: foundational for namespace/network setup in TCP-AO tests; avoids shelling out to `ip`.
- Risks/study notes: `netlink_sock()` has a suspicious `seq_nr++` instead of `(*seq_nr)++`, so sequence-number reuse may be unintended; ACK parsing is minimal and assumes single-message replies.
