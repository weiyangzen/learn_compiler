# Research: sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-gcc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-gcc.h`
Purpose: IPQ9574 GCC reset namespace with BLSP, PCIe x4, NSS, UNIPHY, USB, WCSS, crypto, and interconnect resets. Important symbols include both classical `*_BCR` and many per-path `*_ARES` or explicit `*_RESET` lines for UNIPHY/USB. Dependencies/integration: single GCC DT-facing reset ID space. Risks/study notes: multiple related IPQ families exist nearby; IDs and available blocks differ, so using the wrong family header would be a silent ABI bug.
