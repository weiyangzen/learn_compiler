# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31.c

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-m31.c`
- Purpose: older Qualcomm M31 USB2 HSPHY driver for `ipq5018` and `ipq5332`, using scripted register writes instead of masked per-field tables.
- Important symbols: `m31_phy_regs` encodes `{ offset, value, delay }`; `m31_priv_data` selects the init table and optional `ulpi_mode`; `m31usb_phy` stores MMIO, `vdd` regulator, clock, reset, and table pointer.
- Init/power model: PHY `power_on` enables regulator/clock, pulses reset, optionally zeros `USB2PHY_PORT_UTMI_CTRL2` for ULPI mode, powers up the PHY, then writes the SoC-specific sequence with per-entry delays. `power_off` just powers down and disables clock/regulator.
- Dependencies/integration: platform/MMIO resources, one reset line, one clock, one regulator, devicetree match data, generic PHY provider registration.
- Risks: probe dereferences `of_device_get_match_data()` without a null check; register programming is blind `writel()` with no readback/polling beyond fixed delays; `ulpi_mode` writes raw `0x0` rather than a named bit composition.
- Study notes: `m31_ipq5332_regs` extends the base flow with extra XCFGI tuning for TX/pre-emphasis/current, showing how SoC variants are encoded entirely as data tables.
