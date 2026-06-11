# Research: sources/bpf-next/net/l3mdev/Kconfig

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/l3mdev/Kconfig`
Adds `NET_L3_MASTER_DEV`, a bool gated by `INET || IPV6`, describing glue for L3 master devices such as VRF. Its integration role is purely feature selection for the l3mdev core; study note is that no sub-options or module form exist here, so consumers must select or depend on this symbol elsewhere.
