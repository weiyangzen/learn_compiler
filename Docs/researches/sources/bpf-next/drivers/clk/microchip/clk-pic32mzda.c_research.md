# Research: sources/bpf-next/drivers/clk/microchip/clk-pic32mzda.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/clk-pic32mzda.c`
- Purpose/integration: SoC-specific clock driver for `microchip,pic32mzda-clk`, building the PIC32MZDA clock topology from fixed-rate roots, FRC divider, PLL input mux, system PLL, system clock mux, PB bus clocks, REF oscillators, and optional SOSC. It publishes a onecell provider and clkdev aliases for all IDs in `microchip,pic32-clock.h`.
- Important details/risks: The file is mostly descriptor assembly over `clk-core.c` helpers; notable pieces are the reference-oscillator parent maps, `sys_mux_clk` slew configuration, forced enabling of “critical” clocks `PB2CLK` and `PB7CLK`, and an NMI notifier for failsafe clock monitor events. Risks are old-style direct `clk_register_*` usage plus manual provider setup, optional SOSC behavior gated by DT property `microchip,pic32mzda-sosc`, and dependence on trap/NMI infrastructure for fault reporting only, not recovery.
