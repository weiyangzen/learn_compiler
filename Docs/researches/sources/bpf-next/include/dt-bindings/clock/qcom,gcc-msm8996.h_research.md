# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8996.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8996.h`
Purpose: MSM8996 GCC binding with a very large central namespace spanning interconnect/fabric clocks, USB2/3, SDCC, BLSP1/2, PCIe0-2, UFS, AGGRE NOCs, HMSS/APSS-related clocks, QSPI, and many resets/GDSCs. Integration: core SoC clock ABI for nearly every subsystem and several voteable/power-managed domains. Risks/study notes: multiple logically distinct blocks are present in one file (clocks, resets, GDSCs), and some constants describe interconnect or reference clocks rather than consumer branches; the GDSC list includes HLOS vote domains, so power control is not purely peripheral-centric.
