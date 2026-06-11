# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/crdump.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/crdump.c`
- Purpose: devlink-backed crash dump collection for mlx4 firmware failures, covering full CR space and a small FW health buffer.
- Important symbols/configuration: region names `cr-space` and `fw-health`, snapshot regions created in `mlx4_crdump_init()`, collection entry point `mlx4_crdump_collect()`, and the CR filter/volatile-access toggles in `crdump_enable_crspace_access()` / `crdump_disable_crspace_access()`.
- Dependencies/integration: uses devlink region APIs, PCI BAR0 sizing/mapping, and `dev->caps.health_buffer_addrs`; `catas.c` calls collection during PF error handling.
- Risks/study notes: `snapshot_enable` defaults to false, so collection is opt-in; the static global `crdump_enbale_bit_set` is per-file rather than per-device; collecting CR space reads the entire BAR0 into memory, which is expensive and hardware-sensitive.
