# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb.c

Source group: `group-002984-cbe50afbc1c0`
Grouped report: `Docs/researches/groups/group-002984-cbe50afbc1c0_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb.c`
- Purpose: main Qualcomm QMP USB3 UNI PHY driver for many SoCs/generations, using shared qmp helpers plus per-SoC table data for serdes, TX, RX, PCS, and PCS_USB blocks.
- Important symbols/configuration: `enum qphy_reg_layout` includes autonomous-mode and optional clamp registers. `qmp_v2` through `qmp_v7` register-layout arrays abstract PCS control offsets across hardware generations. `struct qmp_phy_cfg` binds offsets, init tables, regulator requirements, `pcs_usb_offset`, and `has_pwrdn_delay`. `struct qmp_usb_offsets` defines flat resource layouts for v3-v8 blocks.
- Control flow: `qmp_usb_enable()` sequences `qmp_usb_init()` and `qmp_usb_power_on()`. Init enables regulators, asserts/deasserts bulk resets, enables clocks, and clears PCS powerdown. Power-on programs serdes, TX/RX, PCS, optional PCS_USB, optionally delays after powerdown, clears SW reset, starts PCS/SerDes, and polls until `PHYSTATUS` clears. Runtime PM toggles autonomous mode and gates clocks without fully tearing down the PHY.
- Dependencies: Linux PHY/runtime-PM/clk/reset/regulator/platform/of frameworks; shared `phy-qcom-qmp-common.h` helpers; many versioned register headers for PCS/PCS_MISC/PCS_USB. `devm_regulator_bulk_get_const()` is used because regulator loads are encoded in static `regulator_bulk_data`.
- Integration role: `qmp_usb_probe()` chooses SoC config from OF match data, supports both legacy child-node bindings and newer flat layouts, registers a fixed 125 MHz pipe clock provider, creates one PHY, and registers as `qcom-qmp-usb-phy`.
- Risks: this file is extremely data-driven, so review mistakes will usually be in table selection rather than control code. `qmp_usb_parse_dt_legacy()` contains explicit non-exclusive mapping exceptions for `sdx65` and `sm8350` because of overlapping PCS bindings; that is visible binding debt and easy to regress. `glymur_usb3_uniphy_cfg` uses V8 tables but `qmp_v7_usb3phy_regs_layout`, which may be intentional for control-register compatibility but is a coupling worth verifying. Some table literals also merit scrutiny, e.g. `0x048` in `sdx55_usb3_uniphy_rx_tbl`.
- Study notes: read this in three layers: shared lifecycle (`init/power_on/runtime PM`), DT/resource parsing, then per-SoC table bundles. Comparing `offsets` plus `regs` is the fastest way to understand a new compatible entry.
