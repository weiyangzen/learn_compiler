# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sysfs.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sysfs.c`
- Purpose: sysfs diagnostics and management surface for `qlcnic`, including bridged mode, diag mode, beacon/LED control, raw CRB/memory access, eswitch/NPAR/port-mirroring config, flash access on 83xx, and optional hwmon temperature reporting.
- Important symbols: attribute handlers for `bridged_mode`, `diag_mode`, `beacon`, binary attrs `crb`, `mem`, `npar_config`, `pci_config`, `port_stats`, `esw_stats`, `esw_config`, `pm_config`, `flash`; lifecycle helpers `qlcnic_create_sysfs_entries()`, `qlcnic_82xx_add_sysfs()`, `qlcnic_83xx_add_sysfs()`, and hwmon helpers guarded by `CONFIG_QLCNIC_HWMON`.
- Dependencies: uses core driver ops for LED/diag/eswitch/NPAR/flash actions plus Linux sysfs, hwmon, DMA, and endian-swapping helpers. Many operations are gated by device mode, capability bits, or `QLCNIC_DIAG_ENABLED`.
- Integration role: user-visible admin/debug interface. It exposes low-level firmware and switch controls that are not part of normal netdev operations.
- Risks: `qlcnic_83xx_store_beacon()` returns `len` even if LED configuration failed, so userspace may see false success; `qlcnic_83xx_sysfs_flash_write_handler()` uses a `static int flash_mode`, which is global shared state across devices/calls and is race-prone; `qlcnic_83xx_sysfs_flash_bulk_write()` only iterates `count / QLC_83XX_FLASH_WRITE_MAX`, so a non-multiple remainder is silently not written.
- Study notes: raw CRB and 2M memory access are deliberately locked behind `diag_mode`; binary config handlers expect packed struct arrays and explicitly swap 32-bit words for host endianness before/after firmware-facing data.
