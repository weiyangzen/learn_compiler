# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb-legacy.c

Source group: `group-002984-cbe50afbc1c0`
Grouped report: `Docs/researches/groups/group-002984-cbe50afbc1c0_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usb-legacy.c`
- Purpose: legacy USB3 + DP combo PHY driver for older Qualcomm QMP blocks where USB and DP share control through a `dp_com` register block.
- Important symbols/configuration: local `struct qmp_phy_init_tbl` adds `lane_mask`, letting one table carry lane-specific values. `enum qphy_reg_layout` abstracts version-specific PCS registers, while `struct qmp_phy_cfg` bundles init tables, clocks, resets, regulators, and optional `pcs_usb_offset`.
- Control flow: `qmp_usb_legacy_enable()` calls `qmp_usb_legacy_init()` then `qmp_usb_legacy_power_on()`. Init enables regulators, asserts/deasserts resets, enables clocks, programs `dp_com` in `qmp_usb_legacy_init_dp_com()`, and releases PCS powerdown. Power-on programs serdes/lanes/PCS, clears SW reset, starts SerDes/PCS, and polls `PHYSTATUS`. Runtime PM uses `qmp_usb_legacy_enable_autonomous_mode()` / `disable_autonomous_mode()` to leave LFPS/receiver-detect active with clocks gated.
- Dependencies: Linux PHY/runtime-PM/clk/reset/regulator APIs; register headers for PCS v3/v4/v5, PCS misc v3, and DP COM v3. Unlike the newer driver, this file mostly writes tables directly through `qmp_usb_legacy_configure*()` rather than shared qmp helpers.
- Integration role: probe supports legacy child-node and flat DT bindings, registers a fixed 125 MHz pipe clock provider from `clock-output-names`, exposes one PHY, and binds as `qcom-qmp-usb-legacy-phy`.
- Risks: `qmp_usb_legacy_power_on()` always programs `tx2`/`rx2`, but the flat `qmp_usb_legacy_parse_dt()` path never initializes them; that visible asymmetry deserves audit. `qmp_usb_legacy_init_dp_com()` hardcodes USB3+DP mode bits and a default CC1 orientation, so any dynamic mux/orientation policy must live outside this file. The driver also duplicates table-write logic locally instead of reusing common helpers, increasing maintenance drift risk versus the newer USB driver.
- Study notes: compare this file with `phy-qcom-qmp-usb.c`; the key legacy-specific pieces are `dp_com`, `lane_mask`, and the older DT/resource model.
