# Research: sources/bpf-next/include/dt-bindings/clock/aspeed-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/aspeed-clock.h`
Purpose: generic Aspeed DT clock/reset ID header for older SoCs. Important symbols: `ASPEED_CLK_GATE_*` gate IDs, derived/root clocks like `ASPEED_CLK_HPLL`, `ASPEED_CLK_AHB`, `ASPEED_CLK_UART`, and reset IDs `ASPEED_RESET_*`. Dependencies/integration: used by DTS clock consumers and reset consumers targeting the matching Aspeed clock driver. Risks/study notes: this namespace overlaps textually with AST2600 naming but not layout; it mixes gate, clock, and reset IDs in one file without count macros, so consumers must know which ID space a phandle expects.
