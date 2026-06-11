## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`

This chunk is a generated-style C preprocessor register-field map for AMD GFX 8.0 graphics core registers. It defines `_MASK` and `__SHIFT` constants for packed 32-bit hardware register fields, with no functions, types, includes, or executable logic visible in this slice.

Important symbol groups visible here:

- `RLC_SPM_*`: streaming performance monitor sample delays, mux select address/data, ring read pointer, and segment threshold fields.
- `RLC_GPU_IOV_*`: GPU virtualization fields for VF enablement, command execution/status, function IDs, per-VF time quanta, active function ID, microcode/scratch access, SDMA save/restore state, reset requests, interrupt force/disable, and scheduler data.
- `SPI_PS_INPUT_CNTL_0..31`: pixel shader input attribute controls, including offsets, default values, flat shade, cylindrical wrap, point sprite texture flags, duplicate flags, FP16 interpolation, and attribute-valid bits. Later entries omit some fields present in earlier entries, so consumers must use the exact macro set per register.
- `SPI_*`: shader processor interpolation, input enable/address masks, barycentric controls, export formats, arbiter priority/cycles, debug/trap controls, resource reserve controls per CU, context save, shader stage program resources, user data registers, perf counters, debug busy flags, clock gating, wave lifetime limits/status, GDS credits, export buffer sizing, and trap-screen/program address fields.
- `CGTS_*` / `CGTT_*`: clock-gating / clock-throttling control fields, including per-CU blocks and per-unit override/hysteresis controls.
- `SQ_*` / `SQC_*`: shader queue and scalar cache configuration, cache invalidate/writeback controls, DSM controls, random wave priority, register credits, FIFO sizes, shader-rate controls, interrupts, perf counters, bank disable masks, power throttle, timestamps, and thread trace setup.

Dependencies are only the C preprocessor and code that knows the matching register addresses. This file supplies bit layouts, not access helpers; callers must combine these constants with register address definitions and MMIO/register write helpers elsewhere.

Integration role: this header is ABI/binary-tooling-relevant because it encodes hardware-visible bit positions for GPU register programming. Driver code can use these macros to construct register values, extract fields from register reads, configure shader stages, virtualization state, performance counters, clock gating, cache behavior, and debug/thread-trace machinery.

Risks and cautions:

- The chunk begins and ends mid-file, so surrounding include guards, comments, address definitions, and trailing thread-trace fields are not visible.
- Reserved fields are explicitly defined in many registers; code should avoid writing nonzero reserved bits unless hardware documentation requires it.
- Repeated generated names like `TYPE_MASK_MASK`, `QUEUE_MASK_MASK`, `SQC_BANK_MASK_MASK`, and `VM_ID_MASK_MASK` are intentional-looking macro names from field names containing `MASK`; avoid “cleaning” them by hand without checking all uses.
- Many fields are full-width `0xffffffff`, where shifting is zero and masking is still important for consistent generated code paths.
- Similar shader-stage registers are not identical: PS, VS, GS, ES, HS, and LS resource masks differ in fields such as `VGPR_COMP_CNT`, `CU_GROUP_ENABLE`, `LDS_SIZE`, `EXCP_EN`, and stream-output bits.

Study notes: read the names as `REGISTER__FIELD_MASK` plus `REGISTER__FIELD__SHIFT`. For write construction, mask the shifted value into the target field; for reads, mask then shift down. The major conceptual clusters in this chunk are RLC virtualization/perf monitoring, SPI shader frontend/program setup, CGTS/CGTT clock controls, and SQ/SQC execution/cache/performance/debug controls.
