# Research: sources/bpf-next/net/netfilter/Kconfig

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/Kconfig`
- Purpose: top-level Kconfig menu for Netfilter core, connection tracking, NAT, `nf_tables`, Xtables, flow tables, netlink interfaces, and the `ipset`/`ipvs` submenus.
- Important configuration structure:
  - Core toggles: `NETFILTER_INGRESS`, `NETFILTER_EGRESS`, `NETFILTER_NETLINK`, `NETFILTER_BPF_LINK`.
  - Stateful path: `NF_CONNTRACK` gates most conntrack helpers, CT netlink, and NAT (`NF_NAT`).
  - Modern rule engine: `NF_TABLES` plus expression modules such as `NFT_CT`, `NFT_NAT`, `NFT_QUEUE`, `NFT_SOCKET`, `NFT_TPROXY`, `NFT_SYNPROXY`.
  - Legacy/compat path: `NETFILTER_XTABLES`, `NETFILTER_XTABLES_LEGACY`, many `NETFILTER_XT_*` targets/matches.
  - Offload path: `NF_FLOW_TABLE`, `NF_FLOW_TABLE_INET`, `NFT_FLOW_OFFLOAD`.
- Dependencies/integration: this file defines the build-time dependency graph later consumed by `net/netfilter/Makefile`. Many symbols `select` lower-level helpers such as defrag, CRC, nfnetlink, socket lookup, NAT redirect/masquerade, and SYN cookies.
- Risks/constraints:
  - Several options are compatibility shims or deprecated (`NOTRACK`, DCCP, legacy tables), so config combinations may keep old behavior alive unintentionally.
  - `select` chains are dense; enabling a user-facing feature often drags in hidden modules and ABI surface.
  - `NFPROTO_INET` mixed-stack behavior is split across IPv4/IPv6 support and ingress special cases.
- Study notes: read this as the authoritative feature matrix. For runtime behavior, pair each symbol here with the corresponding `obj-$(CONFIG_...)` entry in `Makefile` and implementation file.
