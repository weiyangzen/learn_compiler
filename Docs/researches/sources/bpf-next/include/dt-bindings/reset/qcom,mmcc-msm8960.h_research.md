# Research: sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-msm8960.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,mmcc-msm8960.h`
Purpose: MMCC reset IDs for MSM8960 multimedia blocks. Important symbols span AXI/AHB interface resets plus functional resets for VPE, IJPEG, VFE, HDMI, CSI, VCAP, and SMMU slices. Dependencies/integration: DT ABI for the MSM8960 MMCC provider. Risks/study notes: interface resets and core resets coexist for the same engine, so driver sequencing often matters more than the raw ID list.
