# Research: sources/bpf-next/include/dt-bindings/clock/mt7629-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt7629-clk.h`
Purpose: MT7629 clock binding definitions for top/infra/peri/apmixed and networking/PCIe/USB blocks. Important symbols are similar to MT7622 but pared down, with `CLK_TOP_*` selectors and small `SSUSBSYS`, `PCIESYS`, `ETHSYS`, `SGMIISYS` gate groups.
Dependencies/integration: used in DT for a network-centric SoC where USB, PCIe, and Ethernet clock providers are separate. Risks/study notes: close naming parity with MT7622 helps comparison, but IDs and available clocks differ; reuse across SoCs would be unsafe.
