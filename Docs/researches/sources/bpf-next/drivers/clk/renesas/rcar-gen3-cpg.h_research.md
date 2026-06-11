# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.h

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.h`
- Purpose: interface and type extension header for R-Car Gen3 CPG.
- Important symbols: `enum rcar_gen3_clk_types`, descriptor-construction macros such as `DEF_GEN3_MDSEL`, `DEF_GEN3_OSC`, `DEF_GEN3_RCKSEL`, `DEF_FIXED_RPCSRC_*`, PLL config struct, and key register offsets `CPG_RPCCKCR`/`CPG_RCKCR`.
- Dependencies/integration: SoC-specific clock tables use these macros to encode compact parent/divider/mode-pin relationships consumed by `rcar-gen3-cpg.c`.
- Study notes: many Gen3 descriptor encodings multiplex two parents or dividers into one field, so reading the macros is necessary before interpreting a SoC’s clock table.
