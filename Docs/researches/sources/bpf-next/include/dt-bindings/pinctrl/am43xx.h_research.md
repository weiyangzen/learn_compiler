# Research: sources/bpf-next/include/dt-bindings/pinctrl/am43xx.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/am43xx.h`
Purpose: AM43xx pinctrl bit definitions and helper macros. Important symbols: mux mode constants `MUX_MODE0..9`, pull/input/slew/wakeup bits, deep-sleep `DS0_*` configuration macros, general `PIN_*` helpers, and `AM4372_IOPAD(pa, val)`. Dependencies/integration: used in DTS to emit pinctrl-single style cells. Risks/study notes: `AM4372_IOPAD(pa, val)` intentionally expands to two adjacent cells rather than a normal C expression, so it only makes sense inside DT value lists.
