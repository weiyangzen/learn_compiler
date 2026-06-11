# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/Kconfig

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/Kconfig`
- Purpose: defines common `QTNFMAC` object and the PCIe-facing selectable option.
- Important symbols/config: hidden `config QTNFMAC` tied to `QTNFMAC_PCIE`; visible `config QTNFMAC_PCIE` depends on `PCI && CFG80211`, selects `FW_LOADER` and `CRC32`.
- Dependencies/integration: building PCIe support yields both `qtnfmac.ko` and `qtnfmac_pcie.ko`.
- Risks/study notes: the common module is not user-selectable directly; enablement flows through PCIe support.
