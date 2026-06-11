# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/Kconfig

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/Kconfig`
Purpose: build-time feature gating for the legacy Broadcom 43xx driver family.  
Important symbols/configuration: top-level `B43LEGACY` tristate selects `SSB` and `FW_LOADER`; autosel options enable PCI host and PCICORE support when possible; optional derived booleans enable LEDs and HWRNG; the DMA/PIO `choice` controls transfer mode inclusion and whether runtime module param `pio` is meaningful.  
Dependencies/integration: shapes object inclusion in the Makefile and many `#ifdef CONFIG_B43LEGACY_*` paths in headers/C files.  
Risks/study notes: DMA-only/PIO-only builds materially change runtime behavior and helper availability; debug defaults to `y`, so debugfs/debug assertions are expected in standard builds.
