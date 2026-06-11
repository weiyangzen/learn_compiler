# Research: sources/bpf-next/drivers/dma/milbeaut-xdmac.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/milbeaut-xdmac.c`
- Purpose: Socionext Milbeaut XDMAC memcpy-only dmaengine driver with one queued software descriptor per hardware channel.
- Important symbols: `milbeaut_xdmac_desc` is minimal (`len/src/dst`); `milbeaut_chan_start()` writes length and endpoints, normalizes source/destination burst fields, then sets `M10V_XDDES` start bits; completion IRQ acks `XDDSD`, completes the current descriptor, and starts the next one.
- Dependencies/integration: uses `virt-dma`, per-channel IRQs, OF simple xlate, and dmaengine `DMA_MEMCPY`; global enable/disable is handled by `M10V_XDACS_XE`.
- Risks/study notes: no residue computation beyond `dma_cookie_status`; addresses are written to 32-bit registers even though descriptor fields use `dma_addr_t`; remove path has the same “terminate failure can leak/use-after-free” warning pattern as `milbeaut-hdmac`.
