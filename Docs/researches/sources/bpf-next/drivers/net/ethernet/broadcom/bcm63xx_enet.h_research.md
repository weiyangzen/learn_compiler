# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.h

Source group: `group-002399-b35058c8b5cb`
Grouped report: `Docs/researches/groups/group-002399-b35058c8b5cb_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcm63xx_enet.h`

Purpose: BCM63xx Ethernet private definitions: MIB register IDs, default ring/burst parameters, max MTU rules, runtime stats struct, and the main `bcm_enet_priv` state container used by both MAC and switch modes.

Important symbols/configuration:
- Defaults: `BCMENET_DEF_RX_DESC`, `BCMENET_DEF_TX_DESC`, `BCMENET_DMA_MAXBURST`, `BCMENETSW_DMA_MAXBURST`, `BCMENET_TX_FIFO_TRESH`, `BCMENET_MAX_MTU`.
- MAC MIB register indices `ETH_MIB_*` and switch MIB indices `ETHSW_MIB_*`.
- `struct bcm_enet_mib_counters` holds both MAC and switch-style stat fields.
- `struct bcm_enet_priv` contains MMIO bases, IRQs, DMA rings, RX/TX counters and buffers, PHY state, pause/forced-link settings, clocks, work/timers, switch-port metadata, and DMA configuration knobs.

Dependencies:
- Pulls BCM63xx-specific register and DMA headers plus generic MII/PHY/platform types.
- Strongly coupled to `bcm63xx_enet.c`; field names line up with open/stop, NAPI, stats, and MDIO logic there.

Integration role:
- Central state carrier for both standalone Ethernet MAC and switch CPU-port implementations.
- Encodes hardware variability via platform-populated fields like `dma_has_sram`, `dma_chan_width`, `dma_desc_shift`, `used_ports`, and PHY topology flags.

Risks:
- `struct bcm_enet_mib_counters` is shared across two stat schemes; semantic reuse of fields across MAC/switch mode can be confusing.
- Many runtime decisions depend on platform data filling `bcm_enet_priv` correctly; wrong DMA/PHY fields would cause non-obvious failures.
- RX/TX ring bookkeeping fields are manually managed and reused across both variants, so invariant drift is a maintenance risk.

Study notes:
- This header is the map for reading the large `.c` file: identify which `bcm_enet_priv` fields belong to DMA, PHY, stats, or switch-port logic.
- The split between generic stats/timers/work and variant-specific fields explains why one private struct serves both drivers.
