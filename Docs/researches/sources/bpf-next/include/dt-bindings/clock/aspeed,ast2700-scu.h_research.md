# Research: sources/bpf-next/include/dt-bindings/clock/aspeed,ast2700-scu.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/aspeed,ast2700-scu.h`
Purpose: DT ABI for AST2700 SCU clock IDs, split into `SOC0` and `SOC1` namespaces. Important symbols: `SCU0_CLK_*`/`SCU1_CLK_*` source clocks, `SCU0_CLK_GATE_*`/`SCU1_CLK_GATE_*` gate IDs, and selector-like IDs such as `SCU0_CLK_U2PHY_REFCLKSRC`, `SCU0_CLK_AHBMUX`, `SCU1_CLK_I3C`. Dependencies/integration: consumed by AST2700 clock-controller DT nodes and drivers that index clocks by these exact integers. Risks/study notes: there is an explicit alias (`SCU0_CLK_UART` and `SCU0_CLK_UART_DIV13` both `3`), numbering is domain-local rather than global, and there is no count sentinel, so callers must match the correct SCU block.
