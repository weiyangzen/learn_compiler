# Research: sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq6018.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,gcc-ipq6018.h`
Purpose: GCC reset IDs for IPQ6018, with a dense mix of `*_BCR`, `*_ARES`, clamp enables, port resets, and subsystem-specific lines. Important symbols include NSS, PCIe, UBI, UNIPHY, LPASS, and WCSS reset families. Dependencies/integration: DT ABI for the IPQ6018 GCC reset controller. Risks/study notes: some entries are not literal resets (`*_CLAMP_ENABLE`), but they still occupy reset IDs in the binding; consumers must follow driver semantics rather than assume uniform hardware behavior.
