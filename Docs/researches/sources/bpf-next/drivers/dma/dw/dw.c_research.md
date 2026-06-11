# Research: sources/bpf-next/drivers/dma/dw/dw.c

Source group: `group-001261-6ffe31441b8f`
Grouped report: `Docs/researches/groups/group-001261-6ffe31441b8f_research.md`

## `sources/bpf-next/drivers/dma/dw/dw.c`
- Controller-ops implementation for the standard DW AHB DMAC variant: fills channel config, suspend/resume semantics, bytes/block conversion, CTL_LO composition, naming, and enable/disable wrappers before calling the generic `do_dma_probe()`.
- Key functions are `dw_dma_initialize_chan`, `dw_dma_prepare_ctllo`, `dw_dma_bytes2block`, and `dw_dma_probe/remove`.
- Dependencies: `internal.h` and the generic engine in `core.c`.
- Integration role: acts as the normal backend for `dw_dma_chip_pdata`, while keeping the shared queueing/IRQ logic in `core.c`.
- Study note: most hardware-policy decisions for normal DW DMAC live here, especially handshake polarity, FIFO mode, and master/burst encoding.
