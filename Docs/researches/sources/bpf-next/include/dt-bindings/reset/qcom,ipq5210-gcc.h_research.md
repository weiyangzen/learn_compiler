# Research: sources/bpf-next/include/dt-bindings/reset/qcom,ipq5210-gcc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq5210-gcc.h`
Purpose: GCC reset/areset IDs for IPQ5210 with QUPV3, PCIe, UNIPHY, USB, NSS, MDIO, and QRNG coverage. Important symbols again mix `*_BCR`, `*_ARES`, and plain `*_RESET` entries, especially for PCIe sticky/aux/AHB paths. Dependencies/integration: one GCC reset provider namespace. Risks/study notes: three naming classes imply different hardware actions; consumers should not treat all IDs as equivalent pulse resets.
