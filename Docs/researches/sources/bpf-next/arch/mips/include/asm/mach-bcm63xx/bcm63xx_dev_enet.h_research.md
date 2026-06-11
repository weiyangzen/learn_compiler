# Research: sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_enet.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_enet.h`
Purpose: platform-data contract for BCM63xx Ethernet MAC and switch registration. Key symbols are `struct bcm63xx_enet_platform_data`, `struct bcm63xx_enetsw_platform_data`, `bcm63xx_enet_register`, `bcm63xx_enetsw_register`, and `bcm63xx_enetdmacreg()`; it depends on `linux/if_ether.h`, `bcm63xx_regs.h`, and `struct net_device` callback signatures, and integrates machine/board files with MAC/DMA drivers. Risks/study: many fields are SoC-shape sensitive (`dma_chan_width`, `dma_desc_shift`, internal-vs-external PHY, switch port count), so mismatches can break DMA layout or PHY probing.
