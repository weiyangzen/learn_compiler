# Research: sources/bpf-next/drivers/clk/mvebu/Kconfig

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/Kconfig`
- Purpose: Kconfig menu fragments for the MVEBU clock subsystem, separating common helpers, CPU/core-divider support, AP/CP helper support, and SoC-specific drivers.
- Important symbols/configuration: `MVEBU_CLK_COMMON`, `MVEBU_CLK_CPU`, `MVEBU_CLK_COREDIV`, `ARMADA_AP_CP_HELPER`; SoC options select these internal symbols as needed.
- Dependencies/integration: controls the broad MVEBU object graph built in the matching `Makefile`.
- Risks/study notes: most symbols are invisible bools selected by SoC drivers rather than user-facing options.
