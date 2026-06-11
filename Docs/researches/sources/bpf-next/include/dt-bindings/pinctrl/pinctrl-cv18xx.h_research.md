# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv18xx.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv18xx.h`
Purpose: common pinmux encoding helpers shared by Sophgo CV18xx/SG20xx-family DT headers.

Important symbols/configuration: `PIN_MUX_INVALD` is the sentinel `0xff` used for “no secondary mux”; note the visible typo in the macro name is part of the interface. `PINMUX2(pin, mux, mux2)` packs a 16-bit pin ID plus two 8-bit mux selectors into one 32-bit value. `PINMUX(pin, mux)` is the one-mux convenience wrapper that fills `mux2` with the invalid sentinel.

Dependencies/integration role: this is the shared ABI glue included by `cv1800b`, `cv1812h`, `sg2000`, and `sg2002`. DTS files likely pass these packed integers directly to the driver.

Risks: the misspelling `PIN_MUX_INVALD` should not be “corrected” casually because dependent DTS may already use it. Packing fields into a single integer means bit-width assumptions are fixed; pins above `0xffff` or muxes above `0xff` would overflow the format.

Study notes: this is the only real logic in the CV18xx headers. Everything else is data that feeds these packers.
