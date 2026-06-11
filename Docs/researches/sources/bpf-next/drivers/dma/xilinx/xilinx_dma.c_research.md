# Research: sources/bpf-next/drivers/dma/xilinx/xilinx_dma.c

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dma/xilinx/xilinx_dma.c`
Purpose: unified dmaengine driver for four Xilinx soft IP variants: AXI DMA, AXI VDMA, AXI CDMA, and AXI MCDMA. It maps their register layouts, builds HW descriptors, manages per-channel queues, services IRQs/tasklets, and exposes the dmaengine API plus DT-backed channel lookup.

Important symbols/configuration:
- Large register/bitfield block distinguishes common DMA regs from VDMA direct-mode and MCDMA channelized regs.
- `enum xdma_ip_type`, `struct xilinx_dma_config`, `struct xilinx_dma_device`, and `struct xilinx_dma_chan` are the core dispatch/config objects.
- Four HW descriptor structs mirror ABI-visible ring formats: `xilinx_vdma_desc_hw`, `xilinx_axidma_desc_hw`, `xilinx_aximcdma_desc_hw`, `xilinx_cdma_desc_hw`, all `__aligned(64)`.
- Per-transaction state lives in `struct xilinx_dma_tx_descriptor`; SG segment lifetime differs by IP: AXIDMA/MCDMA use preallocated coherent arrays, VDMA/CDMA use dma pools.
- DT properties directly alter runtime behavior: `xlnx,sg-length-width`, `xlnx,num-fstores`, `xlnx,flush-fsync`, `xlnx,addrwidth`, `xlnx,datawidth`, `xlnx,include-dre`, `xlnx,irq-delay`, `xlnx,genlock-mode`, `xlnx,enable-vert-flip`, `dma-channels`, and clock names.

Dependencies/integration:
- Uses Linux dmaengine core (`dma_cookie_*`, callbacks, residue reporting, `of_dma_controller_register`), device tree, clock framework, DMA pools/coherent allocators, and tasklets.
- Integrates as a platform driver with four `of_device_id` compatibles; `xilinx_dma_probe()` fills `dma_device` capabilities conditionally per IP type.
- Metadata support is wired only when AXI DMA is connected to AXI Stream IP via `DESC_METADATA_ENGINE`, exposing descriptor APP words through `xilinx_dma_metadata_ops`.

Risks:
- The file multiplexes four hardware models through shared lists and type switches, so maintenance risk is high when changing queueing or cleanup semantics.
- `append_desc_queue()` updates only the low 32 bits of `next_desc`; this is correct only if HW ignores/derives upper bits or descriptors are within reachable address space.
- Many state transitions depend on `chan->idle`, `chan->err`, and tasklet/IRQ ordering rather than explicit hardware polling on the hot path.
- Residue reporting is partial: VDMA/simple mode mostly reports zero, AXI DMA direct S2MM uses BTT register heuristics.
- Error recovery differs by IP and by `flush_on_fsync`; recoverable vs fatal status handling is easy to misread.

Study notes:
- Follow the lifecycle: `*_prep_*` builds segments, `xilinx_dma_tx_submit()` queues, `start_transfer` callback programs HW, IRQ handler moves active work to `done_list`, tasklet runs callbacks/freeing.
- The biggest structural split is SG vs simple mode, then IP-specific start/stop/descriptor layout differences.
- Probe path is worth tracing carefully because it assigns direction, IDs, offsets, IRQ index, and start/stop function pointers from DT compatibility.
