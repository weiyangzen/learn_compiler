# Research: sources/bpf-next/drivers/ufs/host/Kconfig

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/Kconfig`
- Purpose: declares Kconfig switches for the UFS host driver family, splitting generic transport bindings (`SCSI_UFSHCD_PCI`, `SCSI_UFSHCD_PLATFORM`) from vendor/platform glue layers.
- Important configuration: most vendor drivers depend on `SCSI_UFSHCD_PLATFORM`; some add stronger gating such as `ARCH_QCOM`, `ARCH_MEDIATEK`, `RESET_CONTROLLER`, `GENERIC_MSI_IRQ`, or `OF`. `SCSI_UFS_VARIABLE_SG_ENTRY_SIZE` auto-enables for `SCSI_UFS_EXYNOS && SCSI_UFS_CRYPTO`, which matters for Exynos FMP’s larger PRDT entries.
- Integration role: this is the build-time contract that decides which objects in `drivers/ufs/host/` are compiled and which platform-specific hooks become reachable from `ufshcd` core.
- Risks: dependency expressions encode platform assumptions; e.g. AMD Versal2 is tied to `ARCH_ZYNQMP`, and wrong Kconfig selections could silently exclude required glue. `select` lines pull in PHY/reset helpers implicitly, so debugging missing runtime pieces starts here.
- Study notes: useful map for understanding the directory layout; each `config` symbol corresponds directly to one or more objects in the companion `Makefile`.
