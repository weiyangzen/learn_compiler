# Research: sources/bpf-next/include/dt-bindings/pinctrl/rzg2l-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/rzg2l-pinctrl.h`
Purpose: Shared Renesas RZ/G2L-family pinmux packing ABI. Important symbols: `RZG2L_PINS_PER_PORT`, `RZG2L_PORT_PINMUX`, and `RZG2L_GPIO`. Dependencies: none. Integration: multiple later Renesas SoC-specific headers wrap these helpers. Risks/study: this is the base encoding contract for several families, so any field-layout change would fan out broadly.
