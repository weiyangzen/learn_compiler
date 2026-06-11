# Research: sources/bpf-next/include/dt-bindings/clock/qcom,sm8550-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,sm8550-gcc.h`
Purpose: SM8550 GCC binding. It is the shared top-level clock ABI for camera/display/GPU, dual PCIe, QUP I2C and wrappers, SDCC, UFS, USB, video, PDM, and interconnect/MMU support, with resets and GDSCs. Risk: some QUP clocks are exported twice conceptually, once via per-serial-engine IDs and once via wrapper clocks.
