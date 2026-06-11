# Research: sources/bpf-next/drivers/phy/intel/phy-intel-lgm-emmc.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/phy-intel-lgm-emmc.c`
- Purpose: Intel Lightning Mountain eMMC PHY driver, conceptually similar to the Keem Bay one but using syscon-backed chiptop registers instead of local MMIO regmap.
- Important symbols/configuration: `struct intel_emmc_phy`, `intel_emmc_phy_power()`, `intel_emmc_phy_power_on/off()`, `FRQSEL_*`, `DR_TY_SHIFT()`, `OTAPDLYSEL_SHIFT()`. The optional `emmcclk` is acquired in `.init`.
- Dependencies/integration: Uses a syscon phandle `intel,syscon`, generic PHY, and an external clock provider from the eMMC controller.
- Risks/study notes: Frequency selection is a coarse quotient of clock / 50 MHz and clamps above 150 MHz while only warning. Like Keem Bay, long DLL lock polling reflects unstable/slow hardware behavior.
