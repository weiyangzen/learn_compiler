# Research: sources/bpf-next/drivers/net/ethernet/amd/Kconfig

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/Kconfig`
- Purpose: build-time configuration menu for AMD Ethernet drivers.
- Important symbols/configuration: top-level `NET_VENDOR_AMD`; per-driver tristates like `A2065`, `AMD8111_ETH`, `PCNET32`, `AMD_XGBE`, `PDS_CORE`; dependency and `select` clauses encode required subsystems such as `CRC32`, `MII`, `PHYLIB`, `NET_DEVLINK`, and `PTP_1588_CLOCK_OPTIONAL`.
- Dependencies: tied to platform symbols (`PCI`, `SBUS`, `ZORRO`, `MACH_DECSTATION`, etc.) and kernel config subsystem semantics.
- Integration role: governs which legacy and modern AMD-family drivers are compiled, including whether shared objects like `7990.o` become reachable through board drivers.
- Risks: feature availability is highly platform-gated; `select` chains can pull in nontrivial dependencies; `AMD_XGBE_DCB` is optional and defaults off.
- Study notes: this file is the quickest way to see the architectural spread of AMD drivers in this subtree and which ones are legacy shared-memory vs. newer PCI/devlink designs.
