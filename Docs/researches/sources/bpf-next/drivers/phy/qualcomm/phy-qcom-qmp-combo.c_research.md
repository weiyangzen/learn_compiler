# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-combo.c

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-combo.c`
- Purpose: main Qualcomm QMP USB3 + DisplayPort combo PHY driver covering many SoCs/generations, with support for USB-only, DP-only, and combined Type-C muxed operation.
- Important symbols: `qmp_phy_cfg` is the core SoC descriptor, bundling register layouts, init tables, per-link-rate DP tables, swing/pre-emphasis tables, callbacks, reset/regulator lists, and quirks; `qmp_combo` is the live device state with MMIO regions, clocks, resets, regulators, USB/DP PHY objects, Type-C state, and refcounts.
- Configuration model: large `qmp_phy_init_tbl` arrays hold SerDes/TX/RX/PCS programming for USB and DP across V3/V4/V5/V6/V8-style hardware; `qmp_combo_offsets` maps a single base resource into sub-blocks; match-table entries only swap data, not core logic.
- Integration role: exposes two PHYs (`QMP_USB43DP_USB3_PHY`, `QMP_USB43DP_DP_PHY`), registers pipe/link/pixel clocks, supports legacy child-node DT bindings and flat modern bindings, hooks Type-C orientation/mode-switch, and enables runtime PM autonomous USB low-power mode.
- DP path: `qmp_combo_dp_serdes_init()` applies base DP SerDes init plus rate-specific tables; `qmp_combo_configure_dp_swing()` converts `phy_configure_opts_dp` voltage/pre-emphasis into register values; versioned callbacks handle AUX init, clock programming, and bring-up/polling differences.
- USB path: `qmp_combo_com_init()` powers common resources and sets USB/DP mode in the combo COM block; `qmp_combo_usb_power_on()` programs SerDes/lanes/PCS, starts the PHY, and polls `PHYSTATUS`; suspend/resume only toggles clocks and autonomous mode when initialized.
- Risks: `qmp_combo_dp_power_on()` ignores the return from `qmp_combo_dp_serdes_init()` and from `configure_dp_phy()`, so unsupported link rates or timeout failures can be silently dropped while `dp_powered_on` becomes true; Type-C mode/orientation handlers manually rebuild init state and adjust counters, which is subtle and easy to regress; the file is dominated by opaque magic-number tables, so audit/debug work depends heavily on matching the right SoC descriptor and register layout.
- Study notes: for understanding behavior, start from `qmp_combo_probe()` → `qmp_combo_com_init()` → `qmp_combo_usb_*` / `qmp_combo_dp_*`; the tables matter, but the control-flow and refcount/mode-switch logic are the real integration points.
