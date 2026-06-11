# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qusb2.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qusb2.c`
- Purpose: Qualcomm QUSB2 USB2 PHY driver with SoC-specific register layouts, initialization tables, efuse tuning, DT overrides, and runtime PM/autoresume support.
- Important symbols/config: `struct qusb2_phy_cfg` selects init tables, register layouts, disable masks, PLL status bits, clock-scheme behavior, and efuse update rules. `struct override_params` holds DT-provided tuning overrides for impedance, HSTX trim, pre-emphasis, bias, charge, and disconnect threshold.
- Dependencies/integration: uses generic PHY, clocks, reset, regulators, optional TCSR syscon, and optional NVMEM cell for HSTX trim. `qusb2_phy_probe()` picks a SoC config from `qusb2_phy_of_match_table`, reads override properties, creates one PHY, and registers it with `of_phy_simple_xlate`.
- Runtime behavior: `qusb2_phy_init()` enables rails/clocks, resets the PHY, writes SoC init tables with layout-aware offsets, applies board overrides and efuse tuning, chooses single-ended vs differential refclk from TCSR, and verifies PLL/core-ready status. Runtime suspend/resume programs DP/DM wake interrupts and optional PLL override/autoresume bits.
- Risks/study notes: DT override values are accepted as raw `u32` and only masked at write time, so out-of-range board data is silently truncated. The init path is tightly coupled to platform register layouts and TCSR clock-scheme semantics; wrong match data or missing efuse assumptions will shift analog tuning rather than fail loudly.
