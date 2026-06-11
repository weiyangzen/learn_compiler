# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-stm32.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-stm32.c`
- Purpose: STM32 MCU/MP1/MP13/MP25 glue with variant ops for syscfg mode programming, ETH_CK source selection/validation, suspend-time clock handling, and optional wake IRQ setup when low-power wake relies on PWR.
- Integration/risk: depends on multiple clocks (`mac-clk-tx`, `mac-clk-rx`, optional `eth-ck`, `ethstp`, `syscfg-clk`), `st,syscon` args, and several DT booleans (`st,ext-phyclk`, `st,eth-clk-sel`, `st,eth-ref-clk-sel`); probe parses variant data, runs init before driver probe, and wires suspend/resume callbacks. Risks are configuration sensitivity and mode/clock coupling: invalid ETH_CK rates are rejected per PHY mode, and MP1/MP13/MP25 differ in register layout and clear/set semantics.
