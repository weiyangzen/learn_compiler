# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8660.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8660.h`
Purpose: MSM8660 GCC binding, similar generation to MDM9615 but targeted at MSM application SoCs. It exports a broad fabric/peripheral/GSBI/USB/RPM/PLL clock namespace with no reset/GDSC section in the visible excerpt. Integration: kernel drivers and DTS use these IDs to request branches from the legacy GCC provider. Risk/study note: names like `AFAB/SFAB/DFAB/CFPB` are topology-specific and are key to understanding old Qualcomm interconnect clocking.
