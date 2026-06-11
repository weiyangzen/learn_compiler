# Research: sources/bpf-next/drivers/soc/aspeed/Kconfig

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/Kconfig`
- Purpose: ASPEED SoC submenu for LPC control/snoop, UART routing, P2A bridge control, and SoC info.
- Important symbols/configuration: `ASPEED_LPC_CTRL`, `ASPEED_LPC_SNOOP`, `ASPEED_UART_ROUTING`, `ASPEED_P2A_CTRL`, `ASPEED_SOCINFO`; most select `REGMAP` and `MFD_SYSCON`.
- Dependencies: `ARCH_ASPEED` or `COMPILE_TEST`; `ASPEED_SOCINFO` selects `SOC_BUS`.
- Integration role: exposes the BMC-host bridge and SoC identification drivers under one vendor menu.
- Risks/study notes: several options create userspace-facing misc devices, so enabling them changes system attack surface.
