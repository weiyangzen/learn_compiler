# Research: sources/bpf-next/include/dt-bindings/clock/ast2600-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/ast2600-clock.h`
Purpose: AST2600-specific DT clock/reset ABI. Important symbols: expanded gate set (`ASPEED_CLK_GATE_*` up to I3C/FSI), core clocks (`ASPEED_CLK_HPLL`..`ASPEED_CLK_FSI`), and reset lines (`ASPEED_RESET_*`). Dependencies/integration: paired with the AST2600 SCU clock/reset driver and referenced from AST2600 DTS clock/reset specifiers. Risks/study notes: reset numbering is sparse and not parallel to clock IDs, `ASPEED_RESET_I3C` and `ASPEED_RESET_I3C_DMA` alias to `39`, and the comment says only non gate-paired resets are listed, so this is not a complete “all resets” catalog.
