# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8960.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-msm8960.h`
Purpose: GCC reset IDs for MSM8960, structurally very similar to MDM9615. Important symbols cover bus fabrics, GSBI, USB, SATA, CE, MSS, and PCIE reset paths. Dependencies/integration: exported as MSM8960 GCC DT ABI. Risks/study notes: there is a probable typo-looking symbol `SATA_RXOOB_RESE`, but as a published macro name it is ABI surface and should be preserved unless coordinated broadly.
