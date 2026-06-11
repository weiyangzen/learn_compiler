# Research: sources/bpf-next/net/psp/psp_nl.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/psp/psp_nl.c`
- Purpose: generic-netlink control plane for PSP devices, associations, key rotation, and stats. It validates user attributes, locks the target `psp_dev`, calls driver ops, and emits replies/multicast notifications.
- Important symbols: `psp_device_get_and_lock()` centralizes device lookup plus access check; `psp_nl_dev_fill()` and `psp_nl_stats_fill()` serialize device/stats state; `psp_nl_key_rotate_doit()`, `psp_nl_rx_assoc_doit()`, and `psp_nl_tx_assoc_doit()` are the main state-changing entry points.
- Dependencies: generic netlink helpers (`genlmsg_*`, `nla_*`), global device registry `psp_devs`/`psp_devs_lock`, per-device ops (`set_config`, `key_rotate`, `rx_spi_alloc`, `get_stats`), and socket/association helpers from PSP core.
- Integration role: bridges userspace management into driver-facing PSP operations; it also publishes async state through `PSP_NLGRP_MGMT` and `PSP_NLGRP_USE`, so protocol observers depend on its attribute encoding and notification timing.
- Risks and study notes: locking/refcount paths are subtle, especially mixed socket/device acquisition in `psp_assoc_device_get_locked()`; dumps iterate under global lock and per-device lock; key parsing enforces version-sized key material and SPI shape, so ABI changes must preserve attribute semantics.
