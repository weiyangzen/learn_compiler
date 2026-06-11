# Research: sources/bpf-next/drivers/net/ethernet/sfc/mtd.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mtd.c`
- Purpose: generic MTD partition wrapper for this NIC family. It adapts NIC-type-specific flash operations into Linux MTD registration, rename, sync, and teardown flows.
- Important symbols: `efx_mtd_add()` initialises each `struct efx_mtd_partition` with standard callbacks, `efx_mtd_remove_partition()` unregisters with retry on `-EBUSY`, and `efx_mtd_remove()` assumes list order matches the original allocation block so it can `kfree(parts)` once all nodes are removed.
- Dependencies/integration/risk/study: depends on function pointers in `efx->type` (`mtd_read/write/erase/sync/rename`). Main risk is lifecycle coupling: add/remove assumes partitions live in one contiguous allocation and that unregister eventually stops returning `-EBUSY`.
