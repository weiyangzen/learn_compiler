# Research: sources/bpf-next/include/dt-bindings/watchdog/aspeed-wdt.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/watchdog/aspeed-wdt.h`
Aspeed watchdog reset-mask definitions for AST2500/2600/2700, including per-bank default masks. It provides bit positions for reset targets across multiple SoC generations, so DT or drivers can describe which subsystems a watchdog timeout should reset. Risk/study note: this is a bitmask ABI, not enumerated IDs, and the presence of multiple banks/defaults means generation-specific interpretation is mandatory.
