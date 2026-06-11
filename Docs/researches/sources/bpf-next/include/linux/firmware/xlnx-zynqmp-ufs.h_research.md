# Research: sources/bpf-next/include/linux/firmware/xlnx-zynqmp-ufs.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/firmware/xlnx-zynqmp-ufs.h`
- Purpose: small firmware API layer for ZynqMP UFS bring-up/calibration helpers.
- Important symbols: readiness checks `zynqmp_pm_is_mphy_tx_rx_config_ready()`, `zynqmp_pm_is_sram_init_done()`, control `zynqmp_pm_set_sram_bypass()`, calibration fetch `zynqmp_pm_get_ufs_calibration_values()`.
- Dependencies/config: `CONFIG_ZYNQMP_FIRMWARE` gated, with `-ENODEV` stubs.
- Integration role: narrow helper header likely consumed by UFS host driver code during PHY/SRAM init.
- Risks: boolean out-params are only meaningful on success; callers must not use stale values after `-ENODEV`/other failures.
- Study notes: included by the main ZynqMP firmware header, so it participates in the overall firmware API surface.
