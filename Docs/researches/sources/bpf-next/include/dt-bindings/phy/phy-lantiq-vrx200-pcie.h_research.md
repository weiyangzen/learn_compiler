# Research: sources/bpf-next/include/dt-bindings/phy/phy-lantiq-vrx200-pcie.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/phy/phy-lantiq-vrx200-pcie.h`
Purpose: mode selectors for the Lantiq VRX200 PCIe PHY reference clock and SSC combinations. Important symbols: `LANTIQ_PCIE_PHY_MODE_*` covering 25/36/100 MHz with and without SSC. Dependencies/integration: used by DT to tune PHY operating mode. Risks/study notes: this header has no include guard, unlike most others here; repeated inclusion is usually benign because the macro definitions match, but it is still a maintainability defect.
