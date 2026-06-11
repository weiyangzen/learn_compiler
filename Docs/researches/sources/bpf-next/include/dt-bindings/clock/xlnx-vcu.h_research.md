# Research: sources/bpf-next/include/dt-bindings/clock/xlnx-vcu.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/xlnx-vcu.h`
Purpose: minimal binding for Xilinx VCU clock channels. Important symbols are encoder/decoder core and MCU clocks plus `CLK_XVCU_NUM_CLOCKS`. Dependencies/integration: VCU drivers and DT clock provider definitions use these small ordinal indices. Risks/study notes: simple fixed ABI; `NUM_CLOCKS` is capacity metadata rather than a selectable clock.
