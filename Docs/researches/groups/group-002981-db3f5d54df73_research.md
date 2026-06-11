## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31-eusb2.c`
- Purpose: Qualcomm M31 eUSB2 PHY driver for `qcom,sm8750-m31-eusb2-phy`; exposes one generic PHY and chains mode/init calls into a required repeater PHY.
- Important symbols: `m31_phy_tbl_entry` drives masked register programming; `m31_eusb2_priv_data` packages setup/override/reset sequences plus `fsel`; `m31eusb2_phy` holds MMIO, regulators (`vdd`, `vdda12`), clock, reset, and repeater.
- Init flow: enable regulators, init repeater, enable ref clock, pulse reset, run `setup_seq`, write `FSEL`, run override/reset tables. `m31eusb2_phy_write_readback()` verifies masked writes via readback.
- Dependencies/integration: Linux PHY, regulator, clk, reset, devicetree match data, and `devm_of_phy_get_by_index()` for the repeater relationship.
- Risks: `m31eusb2_phy_init()` ignores return values from the sequence/write helpers, so register-programming failures can be lost; both cleanup error paths return `0` instead of the original error after repeater/clock failures; sequencing relies on hard-coded magic values with no comments beyond register names.
- Study notes: compared with the older `phy-qcom-m31.c`, this version is more table-driven, adds masked readback verification, and introduces a repeater dependency plus per-SoC private data.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31.c`
- Purpose: older Qualcomm M31 USB2 HSPHY driver for `ipq5018` and `ipq5332`, using scripted register writes instead of masked per-field tables.
- Important symbols: `m31_phy_regs` encodes `{ offset, value, delay }`; `m31_priv_data` selects the init table and optional `ulpi_mode`; `m31usb_phy` stores MMIO, `vdd` regulator, clock, reset, and table pointer.
- Init/power model: PHY `power_on` enables regulator/clock, pulses reset, optionally zeros `USB2PHY_PORT_UTMI_CTRL2` for ULPI mode, powers up the PHY, then writes the SoC-specific sequence with per-entry delays. `power_off` just powers down and disables clock/regulator.
- Dependencies/integration: platform/MMIO resources, one reset line, one clock, one regulator, devicetree match data, generic PHY provider registration.
- Risks: probe dereferences `of_device_get_match_data()` without a null check; register programming is blind `writel()` with no readback/polling beyond fixed delays; `ulpi_mode` writes raw `0x0` rather than a named bit composition.
- Study notes: `m31_ipq5332_regs` extends the base flow with extra XCFGI tuning for TX/pre-emphasis/current, showing how SoC variants are encoded entirely as data tables.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-pcie2.c`
- Purpose: simple Qualcomm PCIe 2.0 PHY driver with one PHY instance plus a fixed-rate 250 MHz pipe clock provider.
- Important symbols: `qcom_phy` stores MMIO, two regulators (`vdda-vp`, `vdda-vph`), `phy_reset`, `pipe_reset`, and `pipe_clk`; `qcom_pcie2_ops` splits `.init/.exit` from `.power_on/.power_off`.
- Power-on sequence: programs refclk source, SSP enable, asserts/deasserts software reset, writes amplitude/de-emphasis/Rx EQ/termination settings, deasserts pipe reset, sets/enables `pipe_clk`, then polls `PCIE20_PARF_PHY_STTS`.
- Dependencies/integration: regulator bulk API, two named resets, pipe clock consumer plus exported fixed-rate source via `clock-output-names`, and standard PHY provider registration.
- Risks: `readl_poll_timeout(..., 1000, 10)` has suspicious argument ordering and may make the timeout effectively immediate; `clk_set_rate()` return value is ignored; tuning values are all hard-coded magic numbers with no variant abstraction.
- Study notes: unlike the QMP PCIe drivers, this driver directly edits PARF/PCS registers in code rather than using large init tables.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-combo.c`
- Purpose: main Qualcomm QMP USB3 + DisplayPort combo PHY driver covering many SoCs/generations, with support for USB-only, DP-only, and combined Type-C muxed operation.
- Important symbols: `qmp_phy_cfg` is the core SoC descriptor, bundling register layouts, init tables, per-link-rate DP tables, swing/pre-emphasis tables, callbacks, reset/regulator lists, and quirks; `qmp_combo` is the live device state with MMIO regions, clocks, resets, regulators, USB/DP PHY objects, Type-C state, and refcounts.
- Configuration model: large `qmp_phy_init_tbl` arrays hold SerDes/TX/RX/PCS programming for USB and DP across V3/V4/V5/V6/V8-style hardware; `qmp_combo_offsets` maps a single base resource into sub-blocks; match-table entries only swap data, not core logic.
- Integration role: exposes two PHYs (`QMP_USB43DP_USB3_PHY`, `QMP_USB43DP_DP_PHY`), registers pipe/link/pixel clocks, supports legacy child-node DT bindings and flat modern bindings, hooks Type-C orientation/mode-switch, and enables runtime PM autonomous USB low-power mode.
- DP path: `qmp_combo_dp_serdes_init()` applies base DP SerDes init plus rate-specific tables; `qmp_combo_configure_dp_swing()` converts `phy_configure_opts_dp` voltage/pre-emphasis into register values; versioned callbacks handle AUX init, clock programming, and bring-up/polling differences.
- USB path: `qmp_combo_com_init()` powers common resources and sets USB/DP mode in the combo COM block; `qmp_combo_usb_power_on()` programs SerDes/lanes/PCS, starts the PHY, and polls `PHYSTATUS`; suspend/resume only toggles clocks and autonomous mode when initialized.
- Risks: `qmp_combo_dp_power_on()` ignores the return from `qmp_combo_dp_serdes_init()` and from `configure_dp_phy()`, so unsupported link rates or timeout failures can be silently dropped while `dp_powered_on` becomes true; Type-C mode/orientation handlers manually rebuild init state and adjust counters, which is subtle and easy to regress; the file is dominated by opaque magic-number tables, so audit/debug work depends heavily on matching the right SoC descriptor and register layout.
- Study notes: for understanding behavior, start from `qmp_combo_probe()` → `qmp_combo_com_init()` → `qmp_combo_usb_*` / `qmp_combo_dp_*`; the tables matter, but the control-flow and refcount/mode-switch logic are the real integration points.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-common.h`
- Purpose: shared table format and write helpers for QMP PHY drivers.
- Important symbols: `struct qmp_phy_init_tbl` stores register `offset`, `val`, debug `name`, and `lane_mask`; `QMP_PHY_INIT_CFG` and `QMP_PHY_INIT_CFG_LANE` generate entries; `qmp_configure_lane()` filters entries by lane mask and writes them; `qmp_configure()` is the all-lanes wrapper.
- Dependencies/integration: requires `struct device`, MMIO `writel()`, and is used by large table-driven drivers like `phy-qcom-qmp-combo.c` and `phy-qcom-qmp-pcie-msm8996.c`.
- Risks: no readback/verification, no delay support, and `name` is a mutable `char *` even though macro instances are string literals.
- Study notes: lane masks are the only mechanism here for per-lane divergence; everything else assumes callers already selected the correct table and base address.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-com-v3.h`
- Purpose: minimal register-offset header for the DP COM block used by QMP V3/V4 combo PHY logic.
- Important symbols: `QPHY_V3_DP_COM_PHY_MODE_CTRL`, `...SW_RESET`, `...POWER_DOWN_CTRL`, `...TYPEC_CTRL`, `...RESET_OVRD_CTRL`.
- Dependencies/integration: consumed by `phy-qcom-qmp-combo.c` to drive combo-mode selection, software resets, and Type-C orientation control.
- Risks: header only defines offsets, so correctness depends entirely on the caller combining them with the right bit definitions and hardware generation.
- Study notes: this is the COM-layer counterpart to the DP PHY headers; it covers shared control, not lane/AUX details.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v2.h`
- Purpose: V2-specific DP PHY register offsets.
- Important symbols: AUX interrupt/BIST registers, `QSERDES_V2_DP_PHY_VCO_DIV`, lane-control registers, and `QSERDES_V2_DP_PHY_STATUS`.
- Dependencies/integration: intended for versioned DP PHY support; not referenced by the visible combo driver subset.
- Risks: mostly a passive constant catalog; the odd commented line `// /* Only for QMP V2 PHY - DP PHY registers */` suggests minor style debt.
- Study notes: offsets differ materially from later V3+ headers, which is why the drivers keep per-version register maps.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v3.h`
- Purpose: V3-specific DP PHY register offsets.
- Important symbols: `QSERDES_V3_DP_PHY_AUX_INTERRUPT_MASK/CLEAR/BIST_CFG`, `...VCO_DIV`, `...TX0_TX1_LANE_CTL`, `...TX2_TX3_LANE_CTL`, `...STATUS`.
- Dependencies/integration: used by `phy-qcom-qmp-combo.c` for V3 DP AUX setup, lane control, and status polling.
- Risks: offsets only; no type safety around mixing V3 definitions with other `regs` layouts.
- Study notes: compare with V4/V6/V8 headers to see why the combo driver routes many accesses through `cfg->regs[...]` instead of hard-coded offsets.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v4.h`
- Purpose: V4-specific DP PHY offset definitions with shifted AUX/status/lane-control locations relative to V3.
- Important symbols: `QSERDES_V4_DP_PHY_AUX_INTERRUPT_MASK/CLEAR`, `...VCO_DIV`, `...TX0_TX1_LANE_CTL`, `...TX2_TX3_LANE_CTL`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: used by V4/V5-style combo configurations and by shared V4 calibration/bring-up code.
- Risks: callers must pair these offsets with the right status-bit expectations; the header itself offers no semantic grouping beyond names.
- Study notes: V4 introduces the `AUX_INTERRUPT_STATUS` offset used by later hardware families.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v5.h`
- Purpose: compact V5-specific DP PHY offset header.
- Important symbols: `QSERDES_V5_DP_PHY_VCO_DIV`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: visible combo code uses V5-family DP tables but largely reuses V4 logic; this header provides the few offsets that changed.
- Risks: sparse header increases the chance that callers accidentally rely on V4 constants for unchanged registers without documenting that dependency.
- Study notes: this file shows that some hardware generations only need delta headers, not full register catalogs.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v6.h`
- Purpose: V6-specific DP PHY offset definitions.
- Important symbols: `QSERDES_V6_DP_PHY_VCO_DIV`, `...AUX_INTERRUPT_STATUS`, `...STATUS`.
- Dependencies/integration: combo driver uses these through `cfg->regs[QPHY_DP_PHY_*]` in V6/V6-N4 based configurations.
- Risks: like V5, correctness depends on mixing these with shared generic DP PHY registers from `phy-qcom-qmp-dp-phy.h`.
- Study notes: V6 is the baseline for several modern SoC configs in the combo driver.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy-v8.h`
- Purpose: V8-specific DP PHY offset header for newer AUX-less/LPFS-oriented DP blocks.
- Important symbols: `QSERDES_V8_DP_PHY_TSYNC_OVRD`, `...AUXLESS_CFG1`, `...LFPS_PERIOD`, `...LFPS_CYC`, `...AUXLESS_SETUP_CYC`, `...AUXLESS_SILENCE_CYC`, lane drive-level registers, and `...STATUS`.
- Dependencies/integration: used by V8 combo configurations and the V8 DP clock/bring-up path in `phy-qcom-qmp-combo.c`.
- Risks: `QSERDES_V8_DP_PHY_AUXLESS_SETUP_CYC` and `QSERDES_V8_DP_PHY_AUXLESS_SILENCE_CYC` are both defined as `0x0d8`, so the V8 driver writes two names to the same register; that may be intentional aliasing or a bad constant, but it is visibly ambiguous.
- Study notes: V8 adds more explicit per-link timing knobs than earlier headers, reflecting the extra programming in `qmp_v8_configure_dp_clocks()`.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-phy.h`
- Purpose: common DP PHY register and bit definitions shared across QMP DP implementations.
- Important symbols: generic DP PHY config/AUX registers (`QSERDES_DP_PHY_CFG*`, `...PD_CTL`, `...MODE`, `...AUX_CFG0-9`), COM bias bits, TX swing/pre-emphasis masks with mux-enable bits, power-down bits, and AUX error mask bits.
- Dependencies/integration: central contract for `phy-qcom-qmp-combo.c`; version-specific headers only fill in the additional offset deltas.
- Risks: many macros are raw hex constants rather than `BIT()`/`GENMASK()` forms, so field structure is less obvious during review.
- Study notes: if tracing DP bring-up, this header explains most magic values written in AUX init, power-down sequencing, and swing selection.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-dp-qserdes-com-v8.h`
- Purpose: register-offset catalog for the dedicated DP QSERDES COM block on V8 hardware.
- Important symbols: offsets for HS clock selection, lock compare, SSC, PLL control, `RESETSM_CNTRL`, `CLK_FWD_CONFIG_1`, `CMN_STATUS`, and `C_READY_STATUS`.
- Dependencies/integration: not included by the visible drivers here, but clearly intended to support V8 DP SerDes programming in other translation units or future refactors.
- Risks: since it is not visibly consumed in this subset, divergence from the USB43 COM naming scheme would be easy to miss.
- Study notes: names mirror many of the V8 USB43 COM fields used in the combo driver, suggesting parallel register topology between dedicated DP and combo blocks.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-msm8996.c`
- Purpose: QMP PCIe PHY driver for MSM8996, structured as one common QMP block plus up to three child-lane PHYs, each with its own pipe clock provider.
- Important symbols: local `qmp_phy_cfg` packages init tables plus required clocks/resets/regulators; `qmp_phy` is the per-lane object; `qcom_qmp` holds shared resources and the common-block refcount; `qmp_pcie_msm8996_serdes_init()` and `qmp_pcie_msm8996_power_on()` implement common/lane bring-up.
- Init model: common init enables regulators, toggles bulk resets, enables clocks, and powers the common block; lane power-on initializes SerDes, deasserts the lane reset, enables the lane pipe clock, applies TX/RX/PCS tables, exits power-down/reset, and polls PCS status. PHY ops use only `.power_on/.power_off`, so helper wrappers perform both init+power-on and power-off+exit.
- Dependencies/integration: expects child DT nodes for each lane with TX/RX/PCS resources, child clocks, and child resets; registers a fixed-rate 125 MHz pipe clock per child using its `clock-output-names`; relies on shared `phy-qcom-qmp-common.h` tables.
- Risks: `qmp_pcie_msm8996_com_exit()` writes start/reset/power-down bits in a counterintuitive order during teardown, which is hard to reason about; the driver assumes the number and ordering of child nodes/resources exactly match hardware layout; there is no runtime PM or abstraction for per-lane error recovery.
- Study notes: this file is a good example of pre-combo QMP structure: shared resource refcounting plus separate lane objects, all driven by large init tables and register-layout indirection.

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-qhp.h`
- Purpose: constant header for QHP-style PCIe Gen3 COM, lane, and PCS register offsets.
- Important symbols: COM PLL/SSC/clock-control registers, extensive lane analog/equalization/UCDR/sigdet controls, and PCS TX magnitude/power-state configuration registers.
- Dependencies/integration: not referenced by the visible `phy-qcom-qmp-pcie-msm8996.c`, so it likely serves other Qualcomm PCIe PHY drivers in the same subtree.
- Risks: very large raw offset surface with no helper macros for fields; easy to mis-program without table-driven structure on the caller side.
- Study notes: unlike the smaller DP offset headers, this one captures a broad analog tuning space, which usually implies the corresponding driver will be heavily data-table based.
