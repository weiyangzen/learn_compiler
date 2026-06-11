# Research: sources/bpf-next/arch/mips/bcm63xx/dev-enet.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-enet.c`
Purpose: platform-device registration for Ethernet MACs, switch, and shared DMA blocks. Important symbols: `bcm63xx_regs_enetdmac`, shared platform device, `bcm63xx_enet_register()`, `bcm63xx_enetsw_register()`. Dependencies: SoC regset/IRQ translation helpers, per-CPU DMA register layouts, platform data structs. Integration: called from board registration after MAC addresses are pulled from NVRAM. Risks/study notes: DMA channel numbering and masks differ on 6345 versus others; internal PHY support is only valid for unit 0; shared DMA device must register first.
