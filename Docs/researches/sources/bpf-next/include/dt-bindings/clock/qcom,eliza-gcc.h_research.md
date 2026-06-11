# Research: sources/bpf-next/include/dt-bindings/clock/qcom,eliza-gcc.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,eliza-gcc.h`
Purpose: Eliza GCC binding covering the main global clock controller. It includes clocks for camera/display/GPU/PCIe/PDM/QUPv3/SDCC/UFS/USB/video, eight power domains, and many block and clock-areset IDs. Integration: this single header is the ABI anchor for many subsystem DTS nodes because GCC is the central provider for shared fabric and peripheral clocks. Risk/study note: multiple namespaces coexist (clocks, GDSCs, resets); some reset names are clock-assert resets rather than whole-block BCRs, so semantics must be read literally.
