# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qcs615-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qcs615-gcc.h`
Purpose: QCS615 GCC binding for shared SoC infrastructure. It spans GPLLs, camera/display/GPU/video interconnect clocks, CE, EMAC, PCIe, QSPI, QUP, SDCC, UFS, USB, audio/SDR-related clocks, resets, and GDSCs, so it is the central DTS ABI outside dedicated subsystem CCs. Risk: the file mixes normal and HW-controlled UFS clocks; the suffixes matter operationally.
