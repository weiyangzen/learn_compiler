# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.h

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.h`
- Purpose: inline MMIO register accessors plus the MMIO-private queue entry definition and public prototypes for MMIO helpers.
- Important symbols: `rt2x00mmio_register_read/write()`, multi-read/multi-write helpers, `struct queue_entry_priv_mmio { __le32 *desc; dma_addr_t desc_dma; }`, and exported transport hooks `rt2x00mmio_regbusy_read()`, `rt2x00mmio_rxdone()`, `rt2x00mmio_flush_queue()`, `rt2x00mmio_initialize()`, `rt2x00mmio_uninitialize()`.
- Dependencies: `linux/io.h` and the rt2x00 core types declared elsewhere.
- Integration role: this header is the ABI between the generic queue/core code and MMIO-backed chip drivers that fill/read hardware descriptors.
- Risks: `rt2x00mmio_register_multiwrite()` uses `__iowrite32_copy(..., length >> 2)`, so callers must provide 32-bit aligned lengths. The busy-read API is documented as FALSE/TRUE style, matching the implementation’s non-errno convention.
- Study notes: this file is intentionally small because most policy lives in `rt2x00mmio.c` or device-specific code; the main thing to remember is that descriptors live out-of-line in coherent DMA memory, unlike some USB/beacon paths.
