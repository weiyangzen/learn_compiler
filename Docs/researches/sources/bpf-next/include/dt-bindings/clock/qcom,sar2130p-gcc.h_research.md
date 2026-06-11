# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sar2130p-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sar2130p-gcc.h`
Purpose: SAR2130P GCC binding. It covers camera/display/GPU/PCIe/USB/QUP/SDCC/video plus DDRSS/IRIS-related clocks, resets, and GDSCs, matching a modem-heavy SoC. Risk: newer additions like `*_SREG` and multiple Iris/video ares/resets make it easy to confuse clock gates with reset-only resources.
