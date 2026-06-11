# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq806x.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq806x.h`
Purpose: Legacy IPQ806x GCC reset namespace with many fabric, PCIe, USB, NSS, GMAC, and crypto resets. Important symbols are mostly raw reset names rather than `*_BCR`, reflecting older Qualcomm style. Dependencies/integration: one flat namespace exported to GCC DT consumers. Risks/study notes: similar names appear across PCIe ports and NSS channels; incorrect line selection is easy because the header encodes no grouping metadata beyond names.
