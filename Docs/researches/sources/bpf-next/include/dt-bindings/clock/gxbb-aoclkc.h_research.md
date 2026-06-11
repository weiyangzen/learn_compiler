# Research: sources/bpf-next/include/dt-bindings/clock/gxbb-aoclkc.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/gxbb-aoclkc.h`
DT binding ABI for Amlogic GXBB always-on clock IDs. It exports a compact 0..13 namespace for AO peripherals and the 32K chain (`CLKID_AO_32K_PRE/DIV/SEL/32K`), consumed by AO clock-controller drivers and DTS clock specifiers; risk is confusing this separate AO domain with the main GXBB clock domain, so study it as a small self-contained always-on island.
