# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8976.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8976.h`
Purpose: MSM8976 GCC binding with a mix of direct branch clocks, source clocks, resets, and multimedia GDSCs. It is especially camera/display/GPU heavy, adding explicit `GFX3D_*` clocks and both functional and source IDs for CAMSS/MDSS/VENUS/USB/SDCC. Integration: used by GCC, multimedia, and consumer DTS nodes on this SoC family. Risk/study note: branch clocks are listed before many of their corresponding source IDs, so array order is not grouped semantically; resets use `RST_*` names rather than `GCC_*_BCR`.
