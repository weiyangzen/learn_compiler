# Research: sources/bpf-next/drivers/dma/st_fdma.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/st_fdma.c`
- **Purpose:** STMicroelectronics FDMA driver using `virt-dma` plus a remoteproc-backed “slim” FDMA core. It supports memcpy, slave SG, and cyclic transfers by building hardware node chains in a DMA pool.
- **Core structures / flow:** `st_fdma_desc` owns `n_nodes` hardware nodes; `st_fdma_xfer_desc()` picks the next queued descriptor, writes count/start registers, and triggers the channel via the remote processor’s peripheral window. The hardware nodes themselves are allocated with `dma_pool_alloc()`.
- **Request-line handling:** `st_fdma_of_xlate()` boots the remoteproc, allocates a slave channel, stores OF-provided request-line/type/config bits, and reserves a paced DREQ line with `st_fdma_dreq_get()` unless the channel is free-running.
- **Preparation:** `st_fdma_prep_dma_memcpy()` builds one free-running node. `st_fdma_prep_dma_cyclic()` builds a circular node chain over equal-size periods. `st_fdma_prep_slave_sg()` builds a linear SG node chain, marking only the last node with interrupt-at-end.
- **Slave configuration:** `config_reqctrl()` translates `dma_slave_config` widths/bursts/direction into FDMA request-control bits and writes them through `dreq_write()`. `fill_hw_node()` then sets static/incrementing endpoint behavior based on direction.
- **IRQ / status:** the IRQ handler inspects controller status, updates `fchan->status`, completes non-cyclic descriptors, triggers cyclic callbacks, and immediately starts the next queued descriptor. Residue is reconstructed by walking the active descriptor’s node list and comparing against the current node pointer/count registers.
- **Integration role:** probe allocates the remoteproc wrapper, initializes `virt-dma` channels, reserves DREQ lines 0 and 31 for FDMA use, registers the DMAengine device, and exposes an OF DMA provider.
- **Visible risks:** `st_fdma_dreq_get()` does not actually search for an alternative free line; it either reserves the requested line or errors. `st_fdma_desc_residue()` ignores its `vdesc` argument and always walks `fchan->fdesc`, so non-running queued descriptors may report misleading residue. The visible call to `dmaenginem_async_device_register()` looks suspiciously misspelled.
- **Study notes:** unlike most DMA drivers here, this one is split across Linux-visible registers and a remoteproc-managed execution environment. The key artifact is the hardware node format, not per-transfer register writes.
