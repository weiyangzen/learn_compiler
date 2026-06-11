# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-intel.h

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-intel.h`
Purpose: Intel-specific hardware definitions shared by the PCI glue. Important symbols: SerDes register numbers and bitfields (`SERDES_GCR*`, power state/rate/clock masks), special MDIO addresses (`INTEL_MGBE_ADHOC_ADDR`, `INTEL_MGBE_XPCS_ADDR`), PTP clock-frequency GPIO encodings, and PMC modphy register indices/values for 1G and 2.5G modes. Dependencies/integration: consumed by `dwmac-intel.c` for MDIO sideband programming, clock-selection GPIO writes, and PMC register programming. Risks/study notes: this is effectively platform firmware/hardware contract data; wrong constants here would misprogram SerDes or modphy lanes without any type-level protection.
