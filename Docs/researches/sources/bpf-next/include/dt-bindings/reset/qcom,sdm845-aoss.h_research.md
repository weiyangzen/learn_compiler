# Research: sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-aoss.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,sdm845-aoss.h`
Purpose: AOSS restart IDs for SDM845 subsystem restarts. Important symbols are subsystem-level restart lines like `AOSS_CC_MSS_RESTART`, `AOSS_CC_GPU_RESTART`, and `AOSS_CC_DISPSS_RESTART`. Dependencies/integration: separate provider from GCC/PDC; DTS reset consumers target the AOSS reset controller. Risks/study notes: these are coarse restart controls, not peripheral resets.
