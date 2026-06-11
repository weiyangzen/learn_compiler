# Research: sources/bpf-next/include/dt-bindings/clock/microchip,mpfs-clock.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/microchip,mpfs-clock.h`
Purpose: PolarFire SoC binding header defining MSS top-level clocks plus a separate Clock Conditioning Circuitry (CCC) ID space. Important symbols include bus/root IDs (`CLK_CPU`, `CLK_AXI`, `CLK_AHB`), peripheral IDs through `CLK_CFM`, PLL tap IDs (`CLK_MSSPLL*`), and the independent `CLK_CCC_*` namespace.
Dependencies/integration: DT consumers must bind to the appropriate provider instance, since MSS and CCC clocks use separate numbering schemes in one file. Risks/study notes: `CLK_MSSPLL` aliases `CLK_MSSPLL0`; that aliasing is intentional ABI, so drivers should not treat them as distinct clocks.
