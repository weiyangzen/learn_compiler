# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-mdm9615.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-mdm9615.h`
Purpose: GCC reset IDs for MDM9615 modem-class SoC, including PCIE, GSBI, CE, SATA, USB, MSS, and RIVA domains. Important symbols show modem/subsystem orientation via `MSS_*`, `GSS_*`, and fabric resets. Dependencies/integration: used by GCC DT reset cells for MDM9615 targets. Risks/study notes: several names closely mirror MSM8960, so reuse across SoCs would be unsafe despite visual similarity.
