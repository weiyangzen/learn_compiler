## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Partial view of an AMD DCN 4.1.0 ASIC register shift/mask header. The visible content is entirely preprocessor metadata: `#define` constants mapping hardware register fields to bit shifts and masks. It contains no functions, structs, control flow, or runtime logic.

Purpose: provide typed-by-name bitfield positions for AMD display hardware blocks so driver code can compose, extract, and update MMIO register values without hard-coded bit arithmetic.

Important visible register groups include:

- `MCIF_WB_*`: writeback buffer status, buffer addresses, chroma/luma sizing, security level, VMID, watermark and p-state controls.
- `MMHUBBUB_*` / `WBIF*`: warmup, memory power, clock gating, soft reset, outstanding counters, and writeback interface controls.
- `AZALIA_*`: HD Audio controller, DMA behavior, CRC controls, codec root/function parameters, stream and endpoint index/data windows, audio power and clock controls.
- `DCHUBBUB_*`: display hub arbitration, self-refresh/p-state watermarks, MALL usage, timeout detection, VM fault reporting, CRC/stat counters, compression buffer and DET sizing, memory power state, debug controls.
- `DCN_VM_*`: display VM context page table controls for contexts `0` through `15`, default address, fault control/status/address fields.
- `HUBP0_*` / `HUBPREQ0_*`: hub pipe 0 surface format, tiling, viewport, request sizing, clocks, MALL, surface addresses, flip control, VMID, TTU/QoS fields.

Dependencies are implicit: this header is meant to be included by AMD DRM display code that also knows the corresponding register addresses, likely from adjacent `*_offset.h`/register definition headers. The `_SHIFT` and `_MASK` names are ABI/binary-tooling-relevant because they encode the hardware register layout expected by the kernel driver for this ASIC generation.

Integration role: this file is a low-level hardware contract layer. Higher-level display code can use macros such as `HUBP0_DCSURF_SURFACE_CONFIG__SURFACE_PIXEL_FORMAT_MASK` with its matching `__SHIFT` to program pixel format, or `DCN_VM_FAULT_STATUS__DCN_VM_ERROR_PIPE_MASK` to decode fault status. The repeated numbered forms (`BUF_1` through `BUF_4`, `CONTEXT0` through `CONTEXT15`, streams/endpoints) expose per-instance hardware slots.

Risks and caveats:

- The chunk begins and ends mid-file, so include guards, generation comments, surrounding register address definitions, and the tail of `HUBPREQ0_DCN_CUR0_TTU_CNTL1` are not visible.
- These constants must match silicon documentation exactly; a wrong mask or shift can silently program the wrong hardware bit.
- Many fields are status/clear/ack bits. Callers must know write-one-to-clear or latch behavior from hardware docs; this header only gives bit positions.
- Repeated macro families are easy to misuse across instances, for example mixing `HUBP0` with another pipe or using luma fields for chroma.

Study notes: read this as generated register-layout data, not hand-authored logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; masks often reveal field width, while shifts reveal placement. Cross-reference with the matching register-address header and driver call sites that use register helper macros to understand actual programming sequences.
