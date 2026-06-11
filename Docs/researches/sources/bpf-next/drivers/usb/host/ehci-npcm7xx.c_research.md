# Research: sources/bpf-next/drivers/usb/host/ehci-npcm7xx.c

Source group: `group-003432-bf1bc67d02f5`
Grouped report: `Docs/researches/groups/group-003432-bf1bc67d02f5_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-npcm7xx.c`
- Purpose/key symbols: Minimal Nuvoton NPCM7xx EHCI glue; probe sets a 32-bit DMA mask, maps BAR0 directly as EHCI caps/regs at offset 0, and registers `usb_add_hcd()`. PM hooks are thin wrappers over `ehci_suspend()`/`ehci_resume()`.
- Dependencies/integration/risks: Depends on DT compatible `nuvoton,npcm750-ehci`, platform IRQ/resource helpers, and shared EHCI core initialization with no custom overrides. Risk surface is low, but there is no SoC-specific reset/clock handling in-view, so correct behavior is assumed to come from firmware/platform state.
