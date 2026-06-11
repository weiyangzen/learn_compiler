# Research: sources/bpf-next/include/dt-bindings/clock/amlogic,a1-peripherals-clkc.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/amlogic,a1-peripherals-clkc.h`
Large flat Amlogic A1 peripheral clock namespace containing root inputs, gates, muxes, dividers, and composite clocks. It integrates as the DT ABI for the peripheral clock controller; the main risk is the density of mixed abstraction levels in one number space, which makes renumbering impossible and provider/client mismatches easy.
