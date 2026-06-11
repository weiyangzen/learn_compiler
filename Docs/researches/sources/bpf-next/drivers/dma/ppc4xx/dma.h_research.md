# Research: sources/bpf-next/drivers/dma/ppc4xx/dma.h

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/ppc4xx/dma.h`
- **Purpose:** Register, bitfield, opcode, and descriptor definitions for the PPC440SPe DMA0/DMA1 engines and shared I2O block.
- **Important symbols/configuration:** FIFO sizing (`DMA0_FIFO_SIZE`, `DMA1_FIFO_SIZE`), config bits (`DMA_CFG_*`), descriptor opcodes (`DMA_CDB_OPC_*`), cued-XOR encoding (`DMA_CUED_*`), RXOR region encodings (`DMA_RXOR123`, `DMA_RXOR124`, `DMA_RXOR125`, `DMA_RXOR12`), and SG index constants.
- **Dependencies:** Consumed directly by `adma.c` for both descriptor construction and MMIO programming. `CONFIG_440SP` changes multiplier/region bit positions, so the ABI of encoded SG addresses is platform-dependent.
- **Integration role:** `struct dma_cdb`, `struct dma_regs`, and `struct i2o_regs` are the binary contract between the driver and hardware. `adma.c` writes these fields directly and assumes these layouts match the hardware manuals.
- **Risks:** Several control fields are encoded into upper address bits (`DMA_CUED_XOR_BASE`, multiplier offsets, region offsets), so address programming is not a simple physical-address write. The `CONFIG_440SP` conditional makes those encodings easy to get wrong when porting or auditing.
- **Study notes:** The key concept is that DMA CDB SG fields are overloaded: they may carry real addresses, XOR-path selectors, RXOR region selectors, and GF multipliers simultaneously.
