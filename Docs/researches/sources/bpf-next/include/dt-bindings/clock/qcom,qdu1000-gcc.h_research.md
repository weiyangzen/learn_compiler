# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qdu1000-gcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qdu1000-gcc.h`
Purpose: QDU1000 top-level GCC binding. It complements the ECPRI CC header with SoC-shared PLLs, PCIe/QUP/USB/SDCC/TSC/PDM/SM bus clocks plus ECPRI-related interconnect and source feeds, resets, and a small GDSC set. Risk: multiple ECPRI-related source clocks live in GCC while the subsystem clocks live in `ecpricc`, so provider boundaries matter.
