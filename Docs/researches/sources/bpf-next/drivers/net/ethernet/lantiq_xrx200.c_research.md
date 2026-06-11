# Research: sources/bpf-next/drivers/net/ethernet/lantiq_xrx200.c

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/lantiq_xrx200.c`
- Purpose: Lantiq/Intel XRX200 PMAC network driver using `xway_dma`, with fragment-based RX assembly and dedicated PMAC register programming.
- Important symbols/configuration:
  - DMA sizing: `XRX200_DMA_DATA_LEN`, burst length `8`, helper sizing functions `xrx200_max_frame_len()`, `xrx200_buffer_size()`, `xrx200_skb_size()`.
  - PMAC registers/bits: `PMAC_RX_IPG`, `PMAC_HD_CTL`, and related header/CRC/tag controls.
  - Lifecycle: `xrx200_probe()`, `xrx200_open()`, `xrx200_close()`, `xrx200_remove()`.
  - DMA/NAPI: `xrx200_dma_init()`, `xrx200_poll_rx()`, `xrx200_tx_housekeeping()`, `xrx200_dma_irq()`.
  - RX assembly: `xrx200_hw_receive()` chains multi-descriptor packets via `frag_list`/`next`.
- Dependencies:
  - Platform IRQs/resources, `xway_dma`, clock framework, OF MAC address retrieval.
- Integration role:
  - Exposes one netdevice backed by separate RX/TX DMA channels and a PMAC register block.
  - Uses NAPI for both RX and TX cleanup; configures PMAC to add/remove headers and CRC around the switch/PMAC boundary.
- Risks:
  - TX path maps DMA but TX completion only `consume_skb()` and clears descriptors; no visible `dma_unmap_single()` in housekeeping.
  - RX path allocates raw fragments, rebuilds SKBs with `build_skb()`, and supports multi-descriptor packets; bugs here can corrupt length/truesize accounting.
  - `xrx200_change_mtu()` only reallocates RX buffers when MTU grows, with partial rollback logic and live-ring mutation.
- Study notes:
  - Focus on PMAC header mode bits first; they explain why RX/TX framing differs from simpler MAC drivers.
  - The receive path’s SOP/EOP handling is the most distinctive logic in this file.
