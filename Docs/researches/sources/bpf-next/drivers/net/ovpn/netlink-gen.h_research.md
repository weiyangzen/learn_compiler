# Research: sources/bpf-next/drivers/net/ovpn/netlink-gen.h

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/netlink-gen.h`
Generated declarations matching `netlink-gen.c`: exported policy arrays, handler prototypes, multicast-group enum, and the `ovpn_nl_family` extern. Integration role is compile-time coupling between generated schema and handwritten netlink handlers elsewhere. Study notes: this is effectively the generated ABI-facing header; changes here imply spec regeneration or UAPI drift.
