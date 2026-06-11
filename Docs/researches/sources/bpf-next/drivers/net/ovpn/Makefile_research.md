# Research: sources/bpf-next/drivers/net/ovpn/Makefile

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/Makefile`
Build manifest for the in-kernel OpenVPN data-channel offload module. It assembles `ovpn.o` from transport, crypto, peer, netlink, stats, and protocol-specific objects, including generated netlink code `netlink-gen.o`. Integration role is purely Kbuild composition under `CONFIG_OVPN`. Study notes: file order is useful for mapping subsystem layout; generated netlink sources are first-class build inputs.
