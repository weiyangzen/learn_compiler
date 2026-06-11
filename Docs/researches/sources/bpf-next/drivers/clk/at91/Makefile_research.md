# Research: sources/bpf-next/drivers/clk/at91/Makefile

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/at91/Makefile`
Build manifest for Atmel/Microchip AT91 PMC clock support. It always builds the PMC core pieces and conditionally includes feature blocks (audio PLL, UTMI, USB, generated clocks, etc.) and SoC-specific files like `at91rm9200.o`, `at91sam9260.o`, `sama5d*`, and `sam9x*`. Integration role is the top-level linker map for AT91 clock provider implementations. Study note: many SoC objects share common helpers through `pmc.o` and related files not shown here.
