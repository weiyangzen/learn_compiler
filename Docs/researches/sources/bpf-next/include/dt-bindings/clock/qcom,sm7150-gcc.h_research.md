# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm7150-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm7150-gcc.h`
Purpose: SM7150 GCC binding for shared SoC clocks, resets, and GDSCs. It includes CE, CPU VS/RBCPR, NPU, PCIe, QUP, SDCC, TSIF, UFS, USB, VS-control, and rate-source clocks, exposing both functional and voltage-scaling support signals to DTS. Risk: some exported IDs are not consumer-visible leaf clocks in the usual sense (`*_VS_CLK`, `*_CLKREF_CLK`), so misuse is easy.
