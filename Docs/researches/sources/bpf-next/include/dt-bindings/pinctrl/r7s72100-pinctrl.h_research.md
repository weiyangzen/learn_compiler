# Research: sources/bpf-next/include/dt-bindings/pinctrl/r7s72100-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/r7s72100-pinctrl.h`
Purpose: Renesas RZ/A1 pinmux packing helper. Important symbols: `RZA1_PINS_PER_PORT` and `RZA1_PINMUX(b, p, f)` which stores port/pin in low bits and alternate function in upper 16 bits. Dependencies: none. Integration: DTS pinctrl entries pass these packed values to the Renesas driver. Risks/study: the macro is the real ABI contract; altering port size or field placement would break all board data.
