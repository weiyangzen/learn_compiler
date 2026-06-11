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

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v6.h`
Purpose: register-offset header for QMP v6 PCS_AON block.

Important symbols/configuration:
- `QPHY_V6_PCS_AON_CLAMP_ENABLE` at `0x00`.

Dependencies/integration role:
- Pure macro header; intended for drivers that need always-on PCS clamp control on v6 PHYs.

Risks:
- Only one offset is defined, so callers must know surrounding register model elsewhere.

Study notes:
- This file is a versioned address map fragment, not logic.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v8.h`
Purpose: register-offset header for QMP v8 PCS_AON block.

Important symbols/configuration:
- Defines clamp/toggle registers for USB3, USB4, DP, plus `DUMMY_STATUS`.

Dependencies/integration role:
- Supports newer v8 PHYs with multiple AON-controlled protocol domains.

Risks:
- Mixed-protocol naming implies reuse outside PCIe; using wrong domain register would be easy in multi-protocol drivers.

Study notes:
- Compare with v6 AON header: v8 expands from one clamp bit to a richer AON control surface.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v3.h`
Purpose: v3 PCS_MISC offset definitions.

Important symbols/configuration:
- Includes `CLAMP_ENABLE`, oscillator detect config fields, and `PCIE_INT_AUX_CLK_CONFIG1`.

Dependencies/integration role:
- Used by the PCIe driver’s v3 PCS_MISC init tables such as `sdm845_qmp_pcie_pcs_misc_tbl`.

Risks:
- Offsets are protocol-adjacent despite living in a “misc” block; semantic grouping is loose.

Study notes:
- `OSC_DTCT_*` and `INT_AUX_CLK_CONFIG1` recur across later generations with shifted offsets.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v4.h`
Purpose: v4 PCS_MISC offset definitions.

Important symbols/configuration:
- Adds Type-C-oriented controls/status plus `CLAMP_ENABLE` and placeholder status.

Dependencies/integration role:
- Shared PCS_MISC address vocabulary for v4-capable protocol drivers.

Risks:
- Presence of Type-C registers shows PCS_MISC is shared infrastructure, not PCIe-specific.

Study notes:
- Unlike v3, this header does not expose oscillator-detect macros; those moved to PCIe PCS-specific headers for some flows.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v5.h`
Purpose: minimal v5 PCS_MISC offset definitions.

Important symbols/configuration:
- Only `QPHY_V5_PCS_MISC_CLAMP_ENABLE`.

Dependencies/integration role:
- Likely enough for callers that only need clamp control while protocol-specific tuning lives elsewhere.

Risks:
- Very sparse coverage; users must not assume this is a complete v5 PCS_MISC map.

Study notes:
- The 2025 copyright suggests recent header extraction/cleanup, not necessarily new silicon support by itself.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v8.h`
Purpose: minimal v8 PCS_MISC offset definitions.

Important symbols/configuration:
- `QPHY_V8_PCS_MISC_PCS_MISC_CONFIG1`.

Dependencies/integration role:
- Versioned macro fragment for v8 drivers.

Risks:
- Same sparse-header caveat as v5.

Study notes:
- v8 splits more functionality into PCS_AON / PCIe-specific headers, leaving PCS_MISC tiny here.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4.h`
Purpose: full v4 PCIe PCS register map.

Important symbols/configuration:
- Covers power-state configs, endpoint refclk controls, wakeup delays, internal aux clock config, oscillator detect config, equalization presets/configs, and `RXEQEVAL_TIME`.

Dependencies/integration role:
- Supplies offsets used by v4 init tables in the main driver.

Risks:
- Comment “same as PCS_MISC?” signals naming/history ambiguity; the physical block split is not obvious from the header alone.

Study notes:
- This is the most complete reference map among the PCIe PCS headers; later version headers often expose deltas rather than a full map.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4_20.h`
Purpose: reduced PCIe PCS map for v4.20 PHYs.

Important symbols/configuration:
- Key PCIe controls: endpoint refclk drive, oscillator-detect action, Gen3/Gen4 RXEQ eval times, Gen4 EQ config.
- Lane1-specific signal mux/switch controls.

Dependencies/integration role:
- Used by `sdx55`-family style configs and EP lane1 programming paths.

Risks:
- Partial map only; offsets absent here may still exist in hardware but are not needed by visible code.

Study notes:
- Version suffixes like `_v4_20` correspond to meaningful register layout changes, not minor cosmetic revisions.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5.h`
Purpose: v5 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state configs, endpoint refclk drive, wakeup delays, oscillator-detect config/action, EQ config, preset P10 pre/post.

Dependencies/integration role:
- Supports v5-based `pciephy_v5_regs_layout` configs and their PCS_MISC table programming.

Risks:
- Header is narrower than v4; callers need other headers for generic PCS registers.

Study notes:
- v5 continues the same functional themes with shifted addresses.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v5_20.h`
Purpose: v5.20 PCIe PCS offset definitions.

Important symbols/configuration:
- Adds Gen3/Gen4 RXEQ eval, Gen4 pre-gain, RX margining config, plus lane1 controls.

Dependencies/integration role:
- Used by Gen4-capable v5.20 PHY configs such as `sm8450`, `sa8775p`, `sdx65`.

Risks:
- Macro naming mixes `QPHY_V5_20_*` and `QPHY_PCIE_V5_20_*`; callers must use exact names.

Study notes:
- This header marks the shift where margining/FOM knobs become prominent in PCIe Gen4 flows.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6.h`
Purpose: v6 PCIe PCS offset definitions differing from v5.

Important symbols/configuration:
- EQ config, RXEQ eval time, power-state configs, endpoint refclk drive, oscillator-detect actions, lane1 signal controls.

Dependencies/integration role:
- Used by v6-based RC/EP PCS_MISC and lane1 programming, e.g. `sm8550`-derived data.

Risks:
- Narrow delta header; not a complete v6 PCS map.

Study notes:
- The comment explicitly frames this as “different offsets than V5,” so treat it as a migration aid.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_20.h`
Purpose: v6.20 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state, combined TX/RX config, endpoint refclk, oscillator detect, EQ config, Gen3/4 RXEQ eval, RX margining, FOM EQ config.

Dependencies/integration role:
- Central to `sm8550`, `sm8650`, `x1e80100` Gen4 x2 programming.

Risks:
- Typo-like macro `OSC_DTCT_ATCIONS` is baked into API surface; downstream code must mirror it.

Study notes:
- Strongly tied to Gen4 tuning and receiver margining support.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6_30.h`
Purpose: v6.30 PCIe PCS offset definitions for newer/larger topologies.

Important symbols/configuration:
- Similar to v6.20 but with shifted offsets and explicit Gen4 EQ/FOM margining fields.

Dependencies/integration role:
- Used by large-lane x1e80100 Gen4x8 configuration.

Risks:
- Address shifts are substantial; reusing v6.20 tables here would be incorrect.

Study notes:
- Distinct layout likely reflects a larger or reorganized PCS block for wide-link PHYs.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v8.h`
Purpose: v8 PCIe PCS offset definitions.

Important symbols/configuration:
- Power-state, TX/RX config, refclk, oscillator detect, Gen3/4 EQ and FOM config, pre-gain, sigdet level, elecidle delay, additional PCS TX/RX config words.

Dependencies/integration role:
- Supports `kaanapali`/QMP v8-based PCIe PHY configuration in the main driver.

Risks:
- Denser late-generation map increases chance of subtle tuning mismatches.

Study notes:
- This is the first visible PCIe PCS map here that clearly exposes Gen4 and protocol timing knobs together with v8-specific signal-detect controls.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-sgmii.h`
Purpose: generic PCS register offsets for SGMII-mode PHY control.

Important symbols/configuration:
- Start, power-down, software reset, ready status, TX drive and termination controls, `SGMII_MISC_CTRL8`.

Dependencies/integration role:
- Cross-protocol header for non-PCIe QMP drivers.

Risks:
- Shares generic `QPHY_PCS_*` names that could be confused with PCIe/UFS generic PCS symbols.

Study notes:
- Included in this subset as part of the broader QMP register-header family.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v2.h`
Purpose: v2 UFS PCS offset definitions.

Important symbols/configuration:
- PHY start/power-down, TX drive/post-emphasis levels, RX timing/sigdet controls, ready status.

Dependencies/integration role:
- For UFS QMP drivers, not directly used by the PCIe source shown.

Risks:
- Uses older naming/layout conventions; not interchangeable with later UFS versions.

Study notes:
- Good baseline for seeing how QMP PCS layouts evolved across protocols and generations.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v3.h`
Purpose: v3 UFS PCS offset definitions.

Important symbols/configuration:
- Adds mid-term and multi-lane control compared with v2; adjusts TX/RX offsets.

Dependencies/integration role:
- UFS-specific versioned register map.

Risks:
- Sparse map; assumes driver knows which omitted registers are irrelevant.

Study notes:
- Multi-lane control appears explicitly from v3 onward.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v4.h`
Purpose: fuller v4 UFS PCS register map.

Important symbols/configuration:
- Start/power/reset, timer setup, PLL control, BIST, HSGEAR capability, debug bus, linecfg disable, ready status, termination and multi-lane control.

Dependencies/integration role:
- UFS bring-up data/header for v4 hardware.

Risks:
- More knobs mean more dependence on exact per-SoC tuning values.

Study notes:
- This looks structurally closer to later UFS versions; v4 is a major expansion over v2/v3.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v5.h`
Purpose: v5 UFS PCS register map.

Important symbols/configuration:
- Similar to v4 with added `RX_SIGDET_CTRL1`; mostly same control families.

Dependencies/integration role:
- Versioned UFS offset source for newer PHYs.

Risks:
- Header comment/order is slightly inconsistent, but offsets are straightforward.

Study notes:
- v5 appears evolutionary, not a full remap.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-ufs-v6.h`
Purpose: v6 UFS PCS register map.

Important symbols/configuration:
- Adds `PCS_CTRL1`, G5 sync capability/wait, more HS gear controls, post-emphasis levels S4-S7, and revised offsets.

Dependencies/integration role:
- Supports newer high-speed UFS PHY generations.

Risks:
- Considerably richer feature surface; wrong generation mapping would corrupt advanced gear/sync behavior.

Study notes:
- v6 is the clearest sign of UFS feature growth beyond simple start/reset/ready sequencing.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v4.h`
Purpose: v4 USB3 PCS offset definitions.

Important symbols/configuration:
- Autonomous mode, LFPS signaling timing, RXEQ training timing, receiver detect delay, signal-detect startup timer, test control.

Dependencies/integration role:
- USB QMP drivers use this for protocol timing/programming.

Risks:
- Mostly timing/config registers; values are likely platform-sensitive.

Study notes:
- LFPS and RXEQ training dominate the USB PCS control surface.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v5.h`
Purpose: v5 USB3 PCS offset definitions.

Important symbols/configuration:
- Extends v4 with `LFPS_CONFIG1` and `RXTERMINATION_DLY_SEL`; offsets shift after `0x028`.

Dependencies/integration role:
- Later USB PHY drivers should use this instead of v4.

Risks:
- Near-identical register names with shifted offsets make accidental cross-version reuse dangerous.

Study notes:
- Useful example of why this codebase keeps per-version headers instead of one shared map.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v6.h`
Purpose: compact v6 USB3 PCS offset definitions.

Important symbols/configuration:
- Power state config, autonomous mode control, LFPS IRQ clear/high-count, RXEQ DFE timing, receiver detect delay.

Dependencies/integration role:
- Minimal header for the subset of v6 USB PCS registers visible to current drivers.

Risks:
- Not a full map; readers should not assume missing registers do not exist.

Study notes:
- Later USB headers here are intentionally minimal and task-focused.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcs-usb-v7.h`
Purpose: compact v7 USB3 PCS offset definitions.

Important symbols/configuration:
- Same small set as v6: power, autonomous mode, LFPS IRQ/timing, RXEQ DFE timing, receiver detect delay.

Dependencies/integration role:
- Versioned USB PCS offsets for v7 PHYs.

Risks:
- Because v6/v7 lists are nearly identical, version mismatches may go unnoticed until hardware-specific behavior diverges.

Study notes:
- In this subset, v7 looks like a straightforward carry-forward of the minimal v6 USB PCS interface.
