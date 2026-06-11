# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie.c

Source group: `group-002982-df0ece8edb45`
Grouped report: `Docs/researches/groups/group-002982-df0ece8edb45_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie.c`
Purpose: Qualcomm QMP PCIe PHY platform driver for many SoC generations. It maps PHY sub-blocks, programs per-SoC register init tables, exposes Linux `phy_ops`, registers fixed-rate pipe/aux clocks, and binds compatible strings to `qmp_phy_cfg` variants.

Important symbols/configuration:
- `enum qphy_reg_layout` plus `pciephy_v*_regs_layout[]`: abstract a small set of control/status offsets (`SW_RESET`, `START_CTRL`, `PCS_STATUS`, `POWER_DOWN_CONTROL`) that move across PHY generations.
- Hundreds of `static const struct qmp_phy_init_tbl ...[]`: hard-coded register/value sequences for SerDes, TX, RX, PCS, PCS_MISC, lane1, shared-lane, and alternate RC/EP flows. These are the real hardware bring-up recipes.
- `struct qmp_pcie_offsets`: layout of memory-mapped sub-blocks within a PHY generation.
- `struct qmp_phy_cfg_tbls` and `struct qmp_phy_cfg`: per-compatible description of lane count, register tables, resets/regulators, offsets, power-down semantics, status bit, and fixed clock rates.
- `struct qmp_pcie`: runtime state for mapped bases, clocks, resets, regulators, mode, and registered clocks.
- Core lifecycle: `qmp_pcie_init()`, `qmp_pcie_power_on()`, `qmp_pcie_power_off()`, `qmp_pcie_exit()`, wrapped by `qmp_pcie_enable()/disable()`.
- DT/setup: `qmp_pcie_parse_dt_legacy()` supports older child-node bindings; `qmp_pcie_parse_dt()` handles newer flat resource layouts; `qmp_pcie_get_4ln_config()` reads `qcom,4ln-config-sel` syscon bit.
- Clock provider path: `phy_pipe_clk_register()`, optional `phy_aux_clk_register()`, `qmp_pcie_register_clocks()`.
- Match table `qmp_pcie_of_match_table[]` is the integration hub from DT compatible string to `qmp_phy_cfg`.

Dependencies/integration role:
- Depends on common helpers/macros from `phy-qcom-qmp-common.h` / `phy-qcom-qmp.h`, especially `qmp_configure()`, `qmp_configure_lane()`, `QMP_PHY_INIT_CFG*`, register bit macros like `SW_RESET`, `SERDES_START`, `PCS_START`, `PHYSTATUS*`.
- Uses Linux PHY, clk, reset, regulator, regmap/syscon, OF, and MMIO APIs.
- Integrates between device tree resources/clocks/resets and hardware-specific init tables. RC/EP differentiation is data-driven via `tbls_rc`/`tbls_ep`.

Risks:
- Table-driven hardware code is fragile: a wrong value or wrong table pairing silently breaks link training.
- Several configs reuse tables across SoCs; that reduces duplication but can hide subtle SKU-specific assumptions.
- `skip_init` trusts bootloader-programmed state if `phy_nocsr` exists and a few bits match; partial bootloader init could pass these checks yet still leave mismatched tuning.
- Large lane-count/topology cases (`4ln`, `8ln`, `port_b`, `txz/rxz`, `ln_shrd`) are easy to misread because programming order matters.
- Some configs intentionally omit tables; if `tbls.serdes_num` is zero and `skip_init` is false, probe-time operation fails with `-ENODATA`.

Study notes:
- Read this as a data-driven framework: offsets + init tables + minimal control logic.
- For any compatible, trace `of_match_table` -> `qmp_phy_cfg` -> `offsets`/`tbls`/`tbls_rc`/`tbls_ep` -> `qmp_pcie_init_registers()`.
- Pay attention to special cases: legacy DT parsing, QHP variant with no RX block, `pcs_lane1`, `ln_shrd`, alternate RC/EP tuning, and four-lane split-port initialization.
