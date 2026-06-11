# Research: sources/bpf-next/include/dt-bindings/pinctrl/r7s9210-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/r7s9210-pinctrl.h`
Purpose: Renesas RZ/A2 pinctrl constants with explicit port names and packers. Important symbols: `PORT0`..`PORTM`, `RZA2_PINS_PER_PORT`, `RZA2_PINMUX`, and `RZA2_PIN`. Dependencies: none. Integration: DTS can either name a pin globally with `RZA2_PIN` or encode mux+pin with `RZA2_PINMUX`. Risks/study: hardware-manual naming is preserved, including the skipped `I` port and note about `PM_0/1` labels.
