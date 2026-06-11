# Research: sources/bpf-next/include/dt-bindings/clock/sophgo,sg2042-clkgen.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sophgo,sg2042-clkgen.h`
SG2042 `clkgen` binding exposes divider, gate, and mux IDs in one provider-local space. The three families (`DIV_*`, `GATE_*`, `MUX_*`) directly mirror clockgen hardware roles across DDR, CPU, timers, Ethernet, and storage, so tracing a clock path usually means combining this header with the separate SG2042 PLL and RP gate bindings.
