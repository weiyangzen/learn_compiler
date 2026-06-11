# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_iudma.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_iudma.h`
Purpose: describes the generic integrated DMA descriptor format used by BCM63xx networking/USB paths. `struct bcm_enet_desc` plus `DMADESC_*` length/ownership/error masks define the ABI between software rings and hardware DMA engines. Risks/study: descriptor bit semantics vary slightly across cores (`ENETDMA_6345_DESC_SHIFT` lives elsewhere), so users must combine this with SoC-specific register definitions.
