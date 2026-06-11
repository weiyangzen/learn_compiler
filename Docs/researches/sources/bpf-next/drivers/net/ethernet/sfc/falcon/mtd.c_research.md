# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/mtd.c

Source group: `group-002640-014b7d991b8f`
Grouped report: `Docs/researches/groups/group-002640-014b7d991b8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/mtd.c`
Purpose: generic MTD partition registration/removal glue for Falcon-family NIC flash/EEPROM access.

Important symbols/configuration: `ef4_mtd_add()` populates `mtd_info` fields from NIC-type callbacks, registers each partition, and chains them on `efx->mtd_list`; `ef4_mtd_remove()` unregisters all partitions in list order and frees the original partition array; `ef4_mtd_sync()` logs sync failures; `ef4_mtd_erase()` delegates erase to `efx->type->mtd_erase()`.

Dependencies/integration role: depends on `struct ef4_nic`, `struct ef4_mtd_partition`, the `ef4_nic_type` MTD callback set, and Linux MTD core registration APIs. It provides the architecture-neutral control plane so board/NIC-specific code only needs to supply per-partition behavior and naming.

Risks: removal spins indefinitely on `-EBUSY` with one-second sleeps, which is robust but can stall teardown. `ef4_mtd_remove()` assumes the partition storage was heap-allocated as one block whose first element is the first list entry. Failure rollback in `ef4_mtd_add()` also depends on list ordering remaining intact.

Study notes: this file is intentionally small; the real device behavior lives behind `efx->type->mtd_*`. The important pattern is that MTD exposure is modeled as a NIC-type capability, not as standalone SPI/NVRAM code.
