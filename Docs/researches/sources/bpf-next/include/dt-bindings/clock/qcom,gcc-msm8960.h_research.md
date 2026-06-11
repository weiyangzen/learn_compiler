# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8960.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8960.h`
Purpose: MSM8960 GCC binding, another early Qualcomm flat namespace with extensive fabric, modem, GSBI, USB, SATA, PLL, and debug clocks. Integration role mirrors MDM9615/MSM8660: DTS and the legacy GCC driver use these integers directly. Risk/study note: because the list is almost entirely clocks with no explicit subgroup comments beyond naming, semantic interpretation depends heavily on Qualcomm naming conventions.
