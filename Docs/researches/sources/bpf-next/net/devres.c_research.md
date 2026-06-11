# Research: sources/bpf-next/net/devres.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/devres.c`
- Purpose: device-managed helpers for `net_device` allocation and registration.
- Important symbols: `devm_alloc_etherdev_mqs`, `devm_register_netdev`, `devm_free_netdev`, `devm_unregister_netdev`.
- Dependencies/integration: uses Linux devres (`devres_alloc/add/find/free`) plus standard netdev APIs (`alloc_etherdev_mqs`, `register_netdev`, `unregister_netdev`, `free_netdev`).
- Configuration/data role: `struct net_device_devres` stores the managed `ndev` pointer for cleanup and matching.
- Risks/study notes: `devm_register_netdev()` explicitly requires the netdev itself to be devres-managed by the same device; otherwise it warns and returns `-EINVAL`. This file only provides managed allocation for Ethernet netdevs, not arbitrary `alloc_netdev*` patterns.
