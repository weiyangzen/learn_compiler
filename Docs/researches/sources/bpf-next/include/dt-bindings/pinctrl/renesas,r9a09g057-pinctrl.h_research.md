# Research: sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g057-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g057-pinctrl.h`
Purpose: RZ/V2H-specific wrapper for the shared RZG2L pin encoding. Important symbols: `RZV2H_P0`..`RZV2H_PB`, `RZV2H_PORT_PINMUX`, and `RZV2H_GPIO`. Dependencies: includes `rzg2l-pinctrl.h`. Integration: DTS uses SoC-local port names but emits the same packed layout expected by the common driver logic. Risks/study: only ports `0-9/A/B` exist here; do not assume other RZ families’ port sets.
