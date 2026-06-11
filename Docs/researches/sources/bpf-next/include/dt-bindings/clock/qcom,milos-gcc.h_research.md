# Research: sources/bpf-next/include/dt-bindings/clock/qcom,milos-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,milos-gcc.h`
Purpose: top-level Milos GCC binding for shared SoC clocks, resets, and power domains. The symbol set spans PLLs, camera/display/GPU/video fabric clocks, PCIe/UFS/USB/QUP/SDCC/PDM blocks, and multiple GDSCs; it is the main ABI surface for non-subsystem clock consumers. Risks are high because the file is large and dense: ordinal drift or confusing similarly named PCIe/UFS hardware-control clocks would break DTS compatibility.
