# Research: sources/bpf-next/drivers/dma/st_fdma.h

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/st_fdma.h`
- **Purpose:** private header defining the ST FDMA hardware node format, request/control bitfields, driver-private channel/device structs, and remoteproc-backed register access macros.
- **Hardware ABI:** `struct st_fdma_hw_node` is the on-device node layout and is explicitly `__aligned(32)`. `next/control/nbytes/saddr/daddr` plus the generic stride/length union form the descriptor format consumed by the FDMA firmware/hardware.
- **Important control macros:** `FDMA_NODE_CTRL_*` encode request mapping, static/incrementing source/destination, security, pause, and interrupt-at-end. `FDMA_REQ_CTRL_*` macros encode burst count, initiator, swap, write/not-read, opcode width, and holdoff.
- **Driver-private state:** `st_fdma_desc` wraps `virt_dma_desc` plus a flexible array of `st_fdma_sw_node`; `st_fdma_chan` stores DMA pool, cached slave config, request-line config, active descriptor, and DMA status; `st_fdma_dev` aggregates channels, remoteproc handle, IRQ, and DREQ allocation bitmap.
- **Integration role:** the macros `fdma_read`, `fchan_read`, `fnode_read`, and `dreq_write` are the shared contract used by `st_fdma.c` to address peripheral, DMEM channel, node, and DREQ control windows.
- **Visible risks:** this header is effectively a hardware/firmware ABI surface. Any mismatch in alignment, offsets, or channel indexing would break descriptor execution. `dreq_lock` exists in `st_fdma_dev`, but the visible `.c` file uses atomic bit operations on `dreq_mask` instead of that lock.
- **Study notes:** if you need to understand `st_fdma.c`, start here: the node format and register macros explain almost all later control flow.
