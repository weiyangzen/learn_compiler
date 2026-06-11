# Research: sources/bpf-next/include/dt-bindings/pinctrl/rzv2m-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/rzv2m-pinctrl.h`
Purpose: Renesas RZ/V2M pinmux packing helpers. Important symbols: `RZV2M_PINS_PER_PORT`, `RZV2M_PORT_PINMUX`, and `RZV2M_GPIO`. Dependencies: none. Integration: DTS pinctrl nodes encode port/pin/function as a single cell consumed by the driver. Risks/study: 16 pins per port differs from several other Renesas families, so copying values across headers is unsafe.
