# Research: sources/bpf-next/drivers/ufs/host/ufs-exynos.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-exynos.c`
- Purpose: large Samsung/Google/Tesla Exynos-family variant driver that layers SoC-specific HCI, UniPro, PHY, clock, crypto, multi-host, and power-management behavior onto ufshcd.
- Important symbols/configuration: core lifecycle is in `exynos_ufs_init/exit`, `exynos_ufs_hce_enable_notify`, `exynos_ufs_link_startup_notify`, `exynos_ufs_pwr_change_notify`, and hibern8/suspend/resume hooks. SoC specialization is data-driven through `exynos_ufs_drv_data` and `exynos_ufs_uic_attr` instances for `exynos7`, `exynosauto`, `exynosauto_vh`, `fsd`, and `gs101`. `gs101` also enables FMP via SMC and overrides PRDT format using `struct fmp_sg_entry`.
- Dependencies: depends on named MMIO संसouces `vs_hci`, `unipro`, `ufsp`, a PHY named `"ufs-phy"`, optional syscon shareability register, many UIC/DME attributes, and generic ufshcd platform PM. Crypto path depends on `CONFIG_SCSI_UFS_CRYPTO`, block crypto APIs, and ARM SMC.
- Integration role: this is the substantive implementation for Exynos-class UFS: it computes and writes PHY timing/capability attributes, negotiates power modes, controls vendor clocks/gating, sets per-request nexus/task-type bits, optionally sets up inline encryption, and selects behavior from DT compatible data.
- Risks: many DME/register writes ignore return codes, so tuning failures can be silent; `exynos_ufs_parse_dt()` mutates shared `uic_attr` structs, meaning per-device DT parsing changes static data at runtime; virtual-host path depends on mailbox protocol that is explicitly incomplete; FMP enablement is platform-sensitive and partially based on downstream-derived magic SMC sequences.
- Study notes: this file is the best example of a vendor driver using `ufs_hba_variant_ops` as a full hardware adaptation layer, not just a thin probe wrapper.
