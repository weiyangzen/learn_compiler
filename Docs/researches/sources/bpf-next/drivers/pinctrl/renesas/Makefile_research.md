# Research: sources/bpf-next/drivers/pinctrl/renesas/Makefile

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/Makefile`
- Purpose: object build map for the Renesas pinctrl subtree.
- Important symbols: common SH PFC backend objects (`core.o`, `pinctrl.o`, `gpio.o`), SoC-specific PFC tables (`pfc-*.o`), and newer standalone drivers (`pinctrl-rza1.o`, `pinctrl-rzg2l.o`, `pinctrl-rzt2h.o`, etc.).
- Dependencies/configuration: driven entirely by `CONFIG_PINCTRL_*` symbols from `Kconfig`. `CONFIG_COMPILE_TEST=y` injects SH CPU include paths for older SoC table files that need architecture-private headers.
- Integration role: expresses code sharing. Examples: `CONFIG_PINCTRL_PFC_R8A7742` builds `pfc-r8a7790.o`, `R8A7743/R8A7744` reuse `pfc-r8a7791.o`, `R8A774A1` reuses `pfc-r8a7796.o`.
- Risks: reuse mappings are easy to miss during maintenance; a new Kconfig symbol can compile successfully yet still fail runtime matching if the corresponding object or OF data was not wired in elsewhere.
- Study notes: this file is the quickest way to see which Renesas SoCs are table aliases versus having dedicated source files.
