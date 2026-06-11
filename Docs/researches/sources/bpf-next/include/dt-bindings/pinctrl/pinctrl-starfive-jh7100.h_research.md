# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-starfive-jh7100.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-starfive-jh7100.h`
Purpose: JH7100 pinctrl binding constants for pad numbering and a packed GPIO-mux encoding. Important symbols: `PAD_GPIO*`, `PAD_FUNC_SHARE*`, `GPIOMUX(n, dout, doen, din)`, `GPO_REVERSE`, extensive `GPO_*` output selectors, `GPI_*` input selectors, and `GPI_NONE`. Dependencies: none. Integration: DTS uses the packed mux word to describe GPIO number, output/input signal routing, and inversion bits consumed by the StarFive pinctrl driver. Risks/study: this is not a simple enum header; the packed bit layout is the key ABI, and reverse-bit use via `0x80000000` deserves attention when debugging signal polarity.
