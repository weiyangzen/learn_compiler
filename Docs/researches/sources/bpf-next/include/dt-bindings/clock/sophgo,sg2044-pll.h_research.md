# Research: sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-pll.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-pll.h`
Purpose: PLL-only ID map for SG2044. Important symbols: `CLK_FPLL*`, `CLK_DPLL*`, `CLK_MPLL*` enumerate 17 PLL outputs. Dependencies/integration: paired with PLL driver/provider nodes, separate from the broader SG2044 clock tree. Risks/study: very small ABI surface, but consumers depend on exact order when selecting specific fabric/DDR/media PLLs.
