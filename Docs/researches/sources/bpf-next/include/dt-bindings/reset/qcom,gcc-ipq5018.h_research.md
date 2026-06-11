# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq5018.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq5018.h`
Purpose: GCC reset/areset IDs for IPQ5018, covering classic block resets and many bus/interface async resets. Important symbols distinguish `*_BCR` from `*_ARES`, with detailed PCIe, UBI, WCSS, and UNIPHY paths. Dependencies/integration: single DT namespace for the IPQ5018 GCC provider. Risks/study notes: this file mixes hard resets and fabric/interface aresets; naming, not numbering, is the only clue, so study driver expectations before using a line for functional reset sequencing.
