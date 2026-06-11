# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hsic.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-usb-hsic.c`
- Purpose: minimal Qualcomm ULPI HSIC PHY driver that enables calibration clocks, programs HSIC mode/calibration registers, and switches pinmux state.
- Important symbols/config: writes `ULPI_HSIC_IO_CAL` and `ULPI_HSIC_CFG`, then sets `ULPI_IFC_CTRL_AUTORESUME` off. `struct qcom_usb_hsic_phy` stores three clocks plus the pinctrl handle.
- Dependencies/integration: ULPI driver, generic PHY, pinctrl, and named clocks `phy`, `cal`, `cal_sleep`.
- Runtime behavior: `power_on()` enables all clocks, sets a fixed periodic calibration interval, enables HSIC calibration, switches pins to `PINCTRL_STATE_DEFAULT`, enables HSIC mode, and disables ULPI autoresume. `power_off()` only disables clocks.
- Risks/study notes: there is no reverse pinctrl transition on power-off and no reset/regulator handling. The code assumes the default pin state is the active HSIC state and never validates alternate low-power states.
