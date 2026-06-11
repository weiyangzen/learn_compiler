# Research: sources/bpf-next/drivers/dma/xilinx/xilinx_dpdma.c

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dma/xilinx/xilinx_dpdma.c`
Purpose: dmaengine driver for ZynqMP DPDMA, specialized for DisplayPort-style memory-to-device streaming with cyclic and repeated interleaved descriptors, multi-channel video grouping, and richer error/debug handling.

Important symbols/configuration:
- `struct xilinx_dpdma_hw_desc` defines the 256-byte-aligned descriptor ABI, including up to five payload page addresses plus CRC fields.
- `struct xilinx_dpdma_chan` layers `virt_dma_chan` with channel register base, pending/active descriptor slots, error tasklet, waitqueue for “no outstanding” drain, and `video_group`/`first_frame` flags.
- Interrupt space is split between normal ISR bits and extended EISR bits; helper masks group per-channel done/no-outstanding/error vs global errors.
- DebugFS hooks implement a small testcase framework (`DESCRIPTOR_DONE_INTR`) that counts descriptor-done IRQs for a selected channel.
- Capability surface is deliberately narrow: only `DMA_MEM_TO_DEV`, cyclic, interleaved, repeat, and load-EOT.

Dependencies/integration:
- Uses `virt-dma` heavily: descriptors are `virt_dma_desc`, queueing comes from `vchan_*`, completion uses `vchan_cookie_complete()` and cyclic callbacks.
- DT integration is minimal in this excerpt: the top-level compatible is `xlnx,zynqmp-dpdma`; channel lookup uses the numeric phandle arg directly as array index.
- Also depends on `dt-bindings/dma/xlnx-zynqmp-dpdma.h` for channel IDs, clock framework, debugfs, waitqueues, and tasklets.

Risks:
- The driver assumes cyclic/repeated streaming semantics; comments explicitly say completion of active descriptors is deferred to VSYNC replacement, not raw done IRQ.
- Grouped video channels only trigger when all selected video channels are ready; misconfiguration of `video_group` can stall launch.
- Error handling reschedules descriptors after pausing/disabling the channel, but repeated failures are only marked via `tx_desc->error` and dumped through debug logs.
- Stop/synchronize behavior depends on pause first, then no-outstanding IRQ or polling; misuse outside the documented terminate/sync order is undefined.
- Alignment requirements are strict: payload base must be 256-byte aligned, interleaved hsize is rounded to 128-bit line-size alignment.

Study notes:
- The key state machine is `desc.pending` versus `desc.active`, with VSYNC deciding when a pending descriptor becomes active.
- `xilinx_dpdma_chan_queue_transfer()` is the best entry point to understand trigger vs retrigger and video-group gating.
- Error flow is intentionally two-stage: top-half masks IRQs and schedules per-channel tasklets, bottom-half polls for drain then resets per-channel software state.
