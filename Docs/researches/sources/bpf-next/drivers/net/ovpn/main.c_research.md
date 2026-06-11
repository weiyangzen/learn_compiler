# Research: sources/bpf-next/drivers/net/ovpn/main.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/main.c`
Registers the `ovpn` rtnl link type and generic netlink family, and defines the OVPN virtual netdevice. Important symbols are `ovpn_setup()` for device capabilities/headroom/MTU, `ovpn_newlink()` / `ovpn_dellink()` for mode selection and peer cleanup, `ovpn_net_init()` / `ovpn_net_uninit()` for GRO cells and multipoint peer-table allocation, and `ovpn_dev_is_valid()`. Dependencies are rtnl link ops, generic netlink registration, GRO, peer/netlink/tcp/udp modules, and `ovpnpriv.h` internal state. Risks/study notes: MP mode allocates large peer indexing structures and disables IPv4 redirects; P2P carrier state depends on peer presence, while MP starts carrier-on immediately.
