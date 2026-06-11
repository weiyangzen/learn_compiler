# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vpe.c

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vpe.c`
- Purpose: TI VPE mem2mem driver exposing a V4L2 M2M node that uses VPDMA + DEI + scaler + CSC for colorspace conversion, scaling, and optional deinterlacing.
- Important symbols/configuration: `vpe_formats[]` defines supported source/destination formats; `vpe_ctx` holds per-instance queues, retained source buffers, motion-vector buffers, descriptor state, and shadow MMR payloads; `device_run()` is the core job builder that emits config/data/control descriptors per transaction.
- Dependencies/integration: uses V4L2 mem2mem/vb2, TI `vpdma`, `sc`, `csc`, runtime PM, and VPE register definitions from `vpe_regs.h`; firmware callback `vpe_fw_cb()` registers the `/dev/video*` node after VPDMA becomes ready.
- Risks/study notes: deinterlacing is stateful and buffer-retaining (`src_vbs[0..2]`, MV ping-pong buffers, alternating field logic), making stop/error paths the most fragile area; size/stride validation is strict because VPDMA requires 16-byte line alignment; shadow-MMR reuse via DMA address comparison is an optimization worth tracing when debugging stale hardware state.
