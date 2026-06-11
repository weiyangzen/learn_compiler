# Research: sources/bpf-next/drivers/net/ovpn/netlink-gen.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/netlink-gen.c`
Auto-generated generic-netlink glue from `Documentation/netlink/specs/ovpn.yaml`. It defines attribute range validators, nested `nla_policy` tables for peers and keys, split ops for peer/key CRUD and swap operations, multicast groups, and the `ovpn_nl_family` descriptor. Dependencies are generic netlink, the generated header, and UAPI `linux/ovpn.h`; integration is the schema/dispatch layer that `main.c` registers. Risks/study notes: because this is generated, manual edits are not intended; it is useful for ABI auditing since it precisely encodes accepted attributes, ranges, and command flags.
