# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mtd.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mtd.c`
- Purpose: adapts NIC-specific flash/NVRAM operations into Linux MTD partitions.
- Important symbols: `efx_mtd_erase()`, `efx_mtd_sync()`, `efx_siena_mtd_add()`, `efx_siena_mtd_remove()`, `efx_siena_mtd_rename()`, and `to_efx_mtd_partition()`.
- Dependencies: MTD core APIs (`mtd_device_register/unregister`), per-device callbacks in `efx->type` (`mtd_read/write/erase/sync/rename`), and `struct efx_mtd_partition` from `net_driver.h`.
- Integration role: initializes each partition’s `mtd_info`, registers it, tracks it in `efx->mtd_list`, and later unregisters/frees the partition array.
- Risks: unregister retry loop spins indefinitely on `-EBUSY` with `ssleep(1)` until success; removal assumes the allocated partition array starts at the first list entry and frees that base pointer after the list is drained.
- Study notes: the implementation is intentionally generic; actual media behavior is delegated entirely through the `efx_nic_type` MTD hooks.
