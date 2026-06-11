# Research: sources/bpf-next/net/tls/Kconfig

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tls/Kconfig`
Kconfig for the kernel TLS subsystem. It defines `CONFIG_TLS` plus optional `TLS_DEVICE` hardware offload and `TLS_TOE` TCP-bypass offload, with dependencies on `INET` and crypto/networking helper symbols.

This file is the build-time feature gate for everything in `net/tls/`. Study note: `TLS_DEVICE` selects extra skb/socket helpers needed by NIC offload, while `TLS_TOE` is explicitly documented as legacy and semantically incompatible with normal Linux networking expectations.
