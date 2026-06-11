# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/Kconfig

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/Kconfig`
Kconfig for the IBM EMAC family on PPC 4xx/Axon-style embedded platforms.

- Purpose: defines the EMAC driver and its tunables.
- Important config: `IBM_EMAC` depends on `PPC_DCR`, selects `CRC32` and `PHYLIB`; tunables include RX/TX buffer counts, NAPI poll weight, RX copy threshold, and debug.
- Platform feature flags: `IBM_EMAC_ZMII`, `IBM_EMAC_RGMII`, `IBM_EMAC_TAH`, `IBM_EMAC_EMAC4`, and several behavior toggles default to `n` and are meant to be selected by SoC/platform code.
- Integration role: separates generic EMAC support from SoC-specific wiring features.
- Risks: feature symbols are intentionally non-user-facing; enabling the wrong combination elsewhere would misdescribe hardware.
- Study notes: unlike eHEA, this subtree is configured as an embedded MAC stack with several internal capability switches.
