# Research: sources/bpf-next/drivers/clk/starfive/Kconfig

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/Kconfig`
- Purpose: build-time feature selection for StarFive clock drivers.
- Important symbols/configuration: base hidden symbol `CLK_STARFIVE_JH71X0`; separate options for JH7100, JH7100 audio, JH7110 PLL/sys/aon/stg/isp/vout; JH7110 SYS selects AUX bus, reset support, and PLL support.
- Dependencies/integration: encodes subsystem split between top-level sys/pll and domain-specific CRGs.
- Risks/study notes: `bool` vs `tristate` matters: sys/pll are builtin-style core pieces, while some domain drivers can be modules.
