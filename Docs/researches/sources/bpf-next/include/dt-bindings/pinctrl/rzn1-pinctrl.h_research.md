# Research: sources/bpf-next/include/dt-bindings/pinctrl/rzn1-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/rzn1-pinctrl.h`
Purpose: Renesas RZ/N1 pinmux binding constants covering a linearized multi-level mux space. Important symbols: `RZN1_PINMUX(_gpio,_func)`, first-level functions `RZN1_FUNC_*`, second-level functions via `RZN1_FUNC_L2_OFFSET`, MDIO-specific subspaces via `RZN1_FUNC_MDIO_OFFSET`, and `RZN1_FUNC_MAX`. Dependencies: none. Integration: DTS can describe complex mux hierarchies with one flattened numeric function ID. Risks/study: the comments are critical because multiple hardware mux levels are intentionally projected into one enum space; derived hardware programming depends on those ranges and offsets.
