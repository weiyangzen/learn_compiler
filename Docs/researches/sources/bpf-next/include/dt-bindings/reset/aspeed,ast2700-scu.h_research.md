# Research: sources/bpf-next/include/dt-bindings/reset/aspeed,ast2700-scu.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/aspeed,ast2700-scu.h`
Purpose: AST2700 SCU reset IDs for two SoC instances. Important symbols: `SCU0_RESET_*` for SOC0 high-bandwidth blocks and `SCU1_RESET_*` for SOC1 peripherals/MCUs/I3C/UART/USB. Dependencies: none. Integration: DTS reset consumers must target the correct SCU provider and use the matching namespace. Risks/study: two separate provider spaces share one header and both start at zero.
