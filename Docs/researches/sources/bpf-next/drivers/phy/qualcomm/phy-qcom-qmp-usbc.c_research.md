# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usbc.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-usbc.c`
- Purpose: Qualcomm QMP USB-C PHY driver covering USB3-only and USB3+DisplayPort combo PHYs. It binds SoC-specific register tables and lane offsets to generic PHY ops for USB and DP.
- Important symbols/config: `struct qmp_phy_cfg` is the core SoC description object; it carries init tables, register layouts, reset/regulator lists, DP callbacks, and optional swing/pre-emphasis tables. `struct qmp_usbc` is the live device state, including USB/DP PHY instances, clocks, resets, regulators, TCSR regmap, Type-C orientation, and init reference counts.
- Dependencies/integration: depends on QMP helper headers (`phy-qcom-qmp-common.h`, `phy-qcom-qmp*.h`), generic PHY, clocks, resets, regulators, `regmap`, runtime PM, and optional Type-C switch support. `qmp_usbc_probe()` parses either legacy child-node bindings or flat bindings, registers output clocks, exposes one or two PHYs, and selects SoC behavior via `of_match`.
- Runtime behavior: `qmp_usbc_com_init()/com_exit()` handle shared regulators/resets/clocks; `qmp_usbc_usb_power_on()/off()` programs USB serdes/lane/PCS tables and waits for `PHYSTATUS`; DP flow uses `qmp_usbc_dp_serdes_init()`, per-link-rate PLL tables, lane swing/pre-emphasis programming, AUX init, and custom link/pixel clocks.
- Risks/study notes: error handling is uneven in the DP path. `qmp_usbc_dp_power_on()` ignores return values from `qmp_usbc_dp_serdes_init()` and `cfg->configure_dp_phy()`, so link-rate/configuration failures can be dropped. USB disable and DP disable paths decrement init counters without guard checks. The file also documents an unresolved DP orientation-flip FIXME, so lane mapping for flipped DP mode is incomplete by design.
