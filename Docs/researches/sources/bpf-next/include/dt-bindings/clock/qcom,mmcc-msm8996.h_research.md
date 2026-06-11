# Research: sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-msm8996.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,mmcc-msm8996.h`
Purpose: MSM8996 MMCC binding with clocks, many resets, and GDSCs for camera, display, GPU, video, MMAGIC interconnect, and FD blocks. The symbol set is much richer than earlier MMCC headers and includes throttling, SMMU, stream, and SPDM resources, so DTS can address more internal multimedia infrastructure directly. Risk: similar names across CAMSS/VFE/CPP/CSI paths and multiple reset domains make copy/paste mistakes likely.
