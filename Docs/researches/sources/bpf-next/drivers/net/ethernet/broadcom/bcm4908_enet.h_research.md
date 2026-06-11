# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bcm4908_enet.h

Source group: `group-002399-b35058c8b5cb`
Grouped report: `Docs/researches/groups/group-002399-b35058c8b5cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm4908_enet.h`

Purpose: Register offsets and DMA descriptor bit definitions for the BCM4908 Ethernet driver.

Important symbols/configuration:
- Top-level ENET, GMAC status, flush, and DMA controller/channel registers.
- Per-channel config/state RAM offsets: `ENET_DMA_CH*_CFG`, `ENET_DMA_CH*_STATE_RAM`, and nested offsets like `ENET_DMA_CH_CFG_INT_MASK`.
- DMA control bits: channel enable, interrupt causes, max burst selector.
- Descriptor control layout: `DMA_CTL_STATUS_*`, `DMA_CTL_LEN_DESC_BUFLENGTH`, shift/mask constants.

Dependencies:
- Consumed directly by `bcm4908_enet.c`; also conceptually paired with `unimac.h` for MAC-side programming.

Integration role:
- Serves as the hardware ABI for programming DMA rings and basic ENET/GMAC state.
- Keeps the driver source readable by naming every MMIO offset and descriptor bit explicitly.

Risks:
- Descriptor bit layout is central to both TX and RX logic; any mistake in length/OWN/SOP/EOP/WRAP usage would immediately break packet transfer.
- `ENET_MIB` block is defined but not meaningfully used in the visible driver, so stats support appears minimal/incomplete here.

Study notes:
- Use this header when tracing `enet_write()` calls in probe/open/DMA setup.
- The driver’s runtime complexity is low largely because this header exposes a simple two-ring DMA programming model.
