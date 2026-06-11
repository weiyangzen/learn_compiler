# Research: sources/bpf-next/include/uapi/linux/dvb/net.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/net.h`
- Defines DVB network-interface control via `struct dvb_net_if` and ioctls `NET_ADD_IF`, `NET_REMOVE_IF`, `NET_GET_IF`; feed types are MPE and ULE.
- This is a thin bridge from MPEG-TS PIDs to kernel netdev instances; the only notable compatibility wrinkle is the preserved old struct/ioctl form without `feedtype`.
