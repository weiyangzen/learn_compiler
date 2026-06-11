# Research: sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa27x.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa27x.c`
- Purpose: PXA27x-specific pin/function table and probe shim on top of the shared PXA2xx engine.
- Important symbols: large `pxa27x_pins[]` alternate-function database; `pxa27x_pinctrl_probe()` mirrors the PXA25x probe flow and delegates to `pxa2xx_pinctrl_init()`.
- Dependencies: same shared PXA2xx header/core, OF match `"marvell,pxa27x-pinctrl"`.
- Integration role: family-specific declarative layer for a larger/more complex mux space than PXA25x.
- Risks: same pointer-stride concern in base register derivation. The function table contains repeated names with different mux encodings per pin; correctness relies on the shared core looking up by both pin/group name and function name when programming hardware.
- Study notes: more multiplexed than PXA25x, including keypad, CIF, USB, AC97/I2S, SSP, LCD, and memory-card signals; a good stress case for the common builder logic.
