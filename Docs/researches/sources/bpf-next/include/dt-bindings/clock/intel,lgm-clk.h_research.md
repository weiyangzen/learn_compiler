# Research: sources/bpf-next/include/dt-bindings/clock/intel,lgm-clk.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/intel,lgm-clk.h`
Intel LGM defines PLL source clocks, derived clocks, miscellaneous clocks, then several gate-clock banks. Important details are alias macros like `LGM_CLK_CQEM = LGM_CLK_SW`, `LGM_CLK_EMMC5 = LGM_CLK_NOC4`, and `LGM_CLK_SATA = LGM_CLK_PCIE`; the risk is assuming every name is unique when some are compatibility aliases.
