# Research: sources/bpf-next/drivers/dma/plx_dma.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/plx_dma.c`
Single-channel PCIe DMAengine driver for PLX/Microsemi switch hardware using an off-chip descriptor ring and write-back completion status.

- Important symbols/config:
  `struct plx_dma_hw_std_desc` is the hardware ring entry: source/destination address halves plus flags/size.
  `struct plx_dma_dev` owns the ring, head/tail indices, coherent descriptor memory, one DMA channel, ISR, and tasklet.
  `PLX_DESC_FLAG_VALID` and write-back status bits (`SUCCESS`, `RD_FAIL`, `WR_FAIL`) define the completion ABI.
- Dependencies/integration:
  PCI probe enables the device, maps BAR0, allocates one IRQ vector, registers a memcpy-only `dma_device`, and uses coherent memory for the descriptor ring.
  Completion path is `ISR -> tasklet -> plx_dma_process_desc() -> cookie complete -> callback/result`.
- Risks:
  `plx_dma_prep_memcpy()` intentionally returns with `ring_lock` held until `tx_submit()`; that unusual contract is fragile if a prepared descriptor is abandoned.
  There is no `device_terminate_all`; abort/stop handling exists only in resource teardown/remove paths.
  Ring space is single-producer/single-consumer style with one shared spinlock; backpressure is simply “no CIRC_SPACE”.
  Hardware control register sequencing is critical; stop waits up to 1s for graceful pause completion.
- Study notes:
  Descriptor completion is detected by the device clearing `PLX_DESC_FLAG_VALID` in the ring entry and writing back residue/error bits into the same word.
  `plx_dma_issue_pending()` does not ring a doorbell per descriptor; it just writes the controller start value after descriptors are marked valid.
