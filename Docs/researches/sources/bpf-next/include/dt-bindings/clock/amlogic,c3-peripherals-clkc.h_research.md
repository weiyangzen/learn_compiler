# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,c3-peripherals-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,c3-peripherals-clkc.h`
Very large C3 peripheral/system/media/NNA clock ID table, mixing gates, AXI clocks, muxes/dividers, and composite outputs. It integrates as the DT/provider ABI for the C3 peripheral clock controller; the main study note is that consumers need exact provider ordering because the header exposes no structure beyond flat IDs.
