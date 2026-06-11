# Research: sources/bpf-next/include/dt-bindings/pinctrl/dra.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/dra.h`
Purpose: DRA7 pinctrl mux, pad, wakeup, and IODELAY helper constants. Important symbols: `MUX_MODE0..15`, `MUX_VIRTUAL_MODE*`, `MODE_SELECT`, pull/input/slew/wakeup bits, convenience `PIN_*` states, `DRA7XX_CORE_IOPAD(pa, val)`, and delay helpers `A_DELAY_PS` / `G_DELAY_PS`. Dependencies/integration: used by DRA7 DTS pinctrl and iodelay nodes. Risks/study notes: `DRA7XX_CORE_IOPAD` is another two-cell DTS macro, not a normal C operator expression; “virtual mode” is explicitly noted as glitch-prone.
