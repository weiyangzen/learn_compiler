# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8974.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8974.h`
Purpose: GCC reset bindings for MSM8974/APQ8974-era platforms using mostly `*_BCR` and restart lines. Important symbols include BLSP1/2, NOC timeouts, USB, SDCC, MMSS, and subsystem restarts. Dependencies/integration: single GCC reset namespace for DT. Risks/study notes: this file is the base style later reused by APQ8084; keeping numeric compatibility matters more than local naming polish.
