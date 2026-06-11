# Research: sources/bpf-next/drivers/net/ethernet/korina.c

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/korina.c`
- Purpose: platform driver for the IDT RC32434 “Korina” on-chip Ethernet controller, implementing descriptor-ring DMA TX/RX, MDIO/MII management, NAPI RX, media polling, and restart-on-timeout.
- Important symbols/configuration:
  - Hardware register overlays: `struct eth_regs`, `struct dma_reg`, `struct dma_desc`.
  - Ring sizes and MTU assumptions: `KORINA_NUM_RDS/TDS = 64`, fixed `KORINA_RBSIZE = 1536`.
  - Core flow: `korina_probe()`, `korina_open()`, `korina_close()`, `korina_init()`, `korina_restart_task()`.
  - Data paths: `korina_send_packet()`, `korina_rx()`, `korina_tx()`.
  - MDIO: `korina_mdio_wait()`, `korina_mdio_read()`, `korina_mdio_write()`.
  - Media handling: `korina_check_media()`, timer-based `korina_poll_media()`.
- Dependencies:
  - Platform resources/IRQs, coherent DMA memory, MII helpers, NAPI, OF MAC address parsing, optional MDIO clock input.
- Integration role:
  - Integrates a MAC block plus separate RX/TX DMA engines exposed as named resources/IRQs.
  - Registers a standard netdevice with ethtool link settings via `mii_if_info`.
- Risks:
  - Driver explicitly documents a hardware erratum: RX `ETH_RX_FD` is unreliable.
  - MTU support is effectively capped by hardcoded receive buffer size; no jumbo support.
  - Descriptor-chain management is custom and stateful (`*_chain_head/tail/status`), making TX queue bugs or restart edge cases likely.
  - Some recovery paths free rings and re-init asynchronously in workqueue context; failures can leave device partially restarted.
- Study notes:
  - Follow the DMA chaining logic in `korina_send_packet()` and `korina_tx_dma_interrupt()` together.
  - RX completion depends on “used byte count” via `DMA_COUNT(rd->control)` and device status bits, not just ownership flags.
