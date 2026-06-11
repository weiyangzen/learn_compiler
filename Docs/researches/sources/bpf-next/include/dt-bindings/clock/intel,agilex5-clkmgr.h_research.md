# Research: sources/bpf-next/include/dt-bindings/clock/intel,agilex5-clkmgr.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/intel,agilex5-clkmgr.h`
Agilex5 clock-manager binding groups fixed-rate clocks, PLL outputs, fixed-factor clocks, gate clocks, and `AGILEX5_NUM_CLKS`. It is a clean vendor ABI for the FPGA/SoC clock manager; study notes should track the transition from oscillator/PLL sources to gated fabric/peripheral clocks, especially the dense gate block `32..81`.
