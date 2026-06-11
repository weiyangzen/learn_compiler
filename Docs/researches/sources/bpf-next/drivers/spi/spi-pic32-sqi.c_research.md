# Research: sources/bpf-next/drivers/spi/spi-pic32-sqi.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-pic32-sqi.c`
- Purpose: PIC32 SQI half-duplex controller driver using DMA buffer descriptors and a controller-owned BD engine rather than per-word PIO.
- Important symbols/config: `struct pic32_sqi`, hardware `struct buf_desc`, software `struct ring_desc`, `pic32_sqi_one_transfer()`, `pic32_sqi_one_message()`, `ring_desc_ring_alloc()`, and SQI config bits such as `PESQI_MODE_DMA`, lane selection, and BD control flags (`BD_DATA_RECV`, `BD_DUAL`, `BD_QUAD`, `BD_LAST`).
- Dependencies/integration: platform SPI controller with `transfer_one_message`, `prepare_transfer_hardware`, `unprepare_transfer_hardware`, DMA-coherent descriptor memory, enabled clocks (`reg_ck`, `spi_ck`), and a single IRQ for BD completion/error.
- Risks: the driver explicitly cannot honor per-transfer `speed_hz`, `bits_per_word`, or delays; it only switches on SPI-device changes. BD length handling uses `sg_dma_len()` directly even though `BD_BUFLEN`/`PESQI_BD_BUF_LEN_MAX` imply a per-descriptor size limit, so large SG segments deserve scrutiny. It is half-duplex only and assumes DMA for all transfers.
- Study notes: read the message path as “build BD chain from SGs -> mark final BD -> start BD processor -> wait for `PESQI_PKTCOMP`”. The ring allocator pre-chains all BD `next` pointers once at init.
