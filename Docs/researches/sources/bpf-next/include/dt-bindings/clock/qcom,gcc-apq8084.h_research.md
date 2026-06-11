# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-apq8084.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-apq8084.h`
Purpose: APQ8084 GCC binding with a very large flat namespace for PLLs, source clocks, branch clocks, and a few GDSCs. Important symbol families cover BLSP, CE, QDSS, DDR/BIMC, SATA, SDCC, USB/UFS, PCIe, TSIF, RPM/SPMI, and many NOC timeout clocks. Integration: central ABI for APQ8084 global clocks used across nearly all DTS peripherals. Risk/study note: this older Qualcomm style mixes roots and branches densely without separate reset definitions in the excerpt, so careful distinction between `*_CLK_SRC` and `GCC_*` branches matters.
