## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

Partial generated-style AMD GPU register offset header for GC 10.1.0. This chunk is almost entirely preprocessor constants mapping symbolic MMIO/register names to hex offsets, plus paired `*_BASE_IDX` selectors. No functions, structs, includes, or guards are visible in this chunk.

Important visible areas:

- CP/CPC/GFX queue control around `0x1e6b-0x1f5a`: DDID base/control, GFX HPD fence registers, MQD/HQD queue state, ring-buffer doorbell/pointer registers, CE queue registers, DMA watch registers, RCIU CAM access, UTCL1 status, and CP soft reset/control.
- `gc_spipdec` base `0xc700`: SPI arbitration, wave/debug trap controls, compute queue reset, CU reservation registers, and shader resource limit controls.
- `gc_cpphqddec` base `0xc800`: compute HQD/HPD queue descriptor registers including PQ/IB/EOP/context-save, dequeue, semaphore, DDID, AQL, and queue status/control.
- `gc_didtdec` and `gc_gccacdec`: DIDT indirect access plus GC CAC, EDC, throttle, power/perf, and CAC indirect registers.
- `gc_tcpdec`: TCP watchpoint and UTCL0/perf counter filter registers.
- `gc_gdspdec`: GDS VMID base/size tables for VMID0-15, GWS/OA per-VMID allocation, reset, context-switch counters, and status registers.
- `gc_gfxdec0` base `0x28000`: graphics context state registers with `BASE_IDX 1`, including DB depth/stencil state, PA scissor/viewport/clip state, CB blend/color target state, VGT draw/tessellation/streamout state, SPI pixel shader input state, and many repeated per-viewport/per-render-target definitions.
- `gc_gfxudec` base `0x30000`: CP user/data path registers for EOP fences, streamout/stat counters, scratch registers, append/atomic/semaphore/coherency/DMA/IB command buffer state, metadata bases, indirect draw/dispatch addresses, and GRBM/VGT user-mode registers. The chunk ends mid-symbol at `mmVGT_IND...`.

Several symbols are aliases for the same offset and base index, which matters for readers and tooling: examples include `mmCPC_DDID_*` and `mmCP_DDID_*`, `mmCPG_RCIU_CAM_DATA_PHASE*`, `mmCP_HPD_MES_ROQ_OFFSETS` and `mmCP_HPD_ROQ_OFFSETS`, `mmCP_HQD_DMA_OFFLOAD` and `mmCP_HQD_OFFLOAD`, `mmCP_PIPEID` and `mmCP_RINGID`, and ME/PFP/GDS atomic aliases.

Dependencies are purely textual from this visible chunk: consumers must include this header and use the `mm...` macros with whatever register access layer understands `*_BASE_IDX`. No bit masks or field shifts are present here, so correct programming requires companion register-field headers or hardware documentation not shown.

Integration role: this file is a hardware address map for AMD DRM GC 10.1.0 support. It lets driver code refer to stable symbolic names instead of raw offsets when programming queues, shader/graphics state, counters, GDS, TCP, SPI, and CP command processor registers.

Risks and study notes:

- Treat values as hardware ABI: changing constants or aliases can break MMIO programming.
- `BASE_IDX` changes from `0` to `1` at visible `gc_gfxdec0/gc_gfxudec` blocks; access helpers likely depend on that distinction.
- Many repeated register families are manually easy to mis-index: VMID0-15, viewport0-15, color target0-7, CU reservation0-15.
- This chunk is partial at both ends, so file guards, licensing, generation metadata, preceding address blocks, and trailing registers are not visible.
