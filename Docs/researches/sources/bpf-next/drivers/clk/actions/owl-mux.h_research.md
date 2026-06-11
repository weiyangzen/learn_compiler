# Research: sources/bpf-next/drivers/clk/actions/owl-mux.h

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/actions/owl-mux.h`
Header for mux clocks. It defines `struct owl_mux_hw`, `struct owl_mux`, macro constructors, helper prototypes, and `hw_to_owl_mux()`. Integration role is standardized mux metadata feeding both direct mux clocks and composite embeddings. Study note: SoC tables typically use `OWL_MUX_HW(...)` inline inside composite macros.
