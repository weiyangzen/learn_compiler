# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.h

Source group: `group-002788-416363a4b1b8`
Grouped report: `Docs/researches/groups/group-002788-416363a4b1b8_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/dma.h`
Purpose: public DMA interface for brcmsmac and the shared hardware register definitions used by `dma.c`.

Important symbols/configuration:
- Direction constants: `DMA_TX`, `DMA_RX`.
- `struct dma64regs`: MMIO register ABI for each DMA channel.
- `enum txd_range`: reclaim semantics for `dma_getnexttxp()` and `dma_txreclaim()`.
- `struct dma_pub`: exported counters/control state visible outside `dma.c`.
- Inline `dma_spin_for_len()`: BCM47xx-specific workaround for RX length visibility races.

Dependencies:
- Linux timing/skbuff headers.
- Forward declarations from `types.h`.
- Consumers in the rest of brcmsmac use this as the narrow DMA API surface.

Integration role:
- Declares attach/init/reset/tx/rx/reclaim helpers used by the common wireless stack.
- Encapsulates the DMA engine so outside code mostly sees `struct dma_pub *`.

Risks:
- `DMA_RANGE_TRANSFERED` is misspelled in the enum; code is consistent locally, but the typo is part of the interface.
- `dma_spin_for_len()` is architecture/config dependent and mutates packet data directly under `CONFIG_BCM47XX`.

Study notes:
- This header is the contract boundary; `dma_pub` is intentionally much smaller than `dma_info`.
- Hardware register layout here must stay aligned with the MMIO programming in `dma.c`.
