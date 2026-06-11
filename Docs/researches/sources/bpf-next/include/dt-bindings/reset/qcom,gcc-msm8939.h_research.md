# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8939.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8939.h`
Purpose: MSM8939 GCC reset bindings, largely matching MSM8916 but with extra UART/camera/USB/CPP entries near the tail. Important symbols add `GCC_BLSP1_UART3_BCR`, `CAMSS_CSI2*`, `GCC_USB_FS_BCR`, and `GCC_CPP_TBU_BCR`. Dependencies/integration: same GCC-style single namespace for DTS. Risks/study notes: very close to MSM8916; the delta set matters, so cross-SoC header substitution would silently mis-map late IDs.
