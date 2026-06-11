# Research: sources/bpf-next/drivers/phy/xilinx/Kconfig

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/xilinx/Kconfig`
- Purpose: adds `CONFIG_PHY_XILINX_ZYNQMP` as the build gate for the ZynqMP GT PHY driver.
- Key configuration: `tristate`, depends on `ARCH_ZYNQMP || COMPILE_TEST`, selects `GENERIC_PHY`, and help text scopes it to ZynqMP High Speed Gigabit Transceiver support.
- Integration/risk/study notes: enabling this symbol is the only visible entry point for `phy-zynqmp.o`; `COMPILE_TEST` keeps it buildable off-target, but runtime usability still assumes ZynqMP-specific DT/resources.
