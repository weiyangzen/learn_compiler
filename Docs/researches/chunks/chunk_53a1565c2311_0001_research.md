# Chunk Research: chunk_53a1565c2311_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 1-2603

## Scope

This chunk is the opening slice of the generated GC 10.1.0 shader-mask header for AMDGPU register fields. It starts with the AMD MIT-style license, opens the `_gc_10_1_0_SH_MASK_HEADER` include guard, and defines bit shift/mask constants for the `gc_sdma0_sdma0dec` address block.

The range is preprocessor data only. It contains no functions, structs, enums, inline helpers, branches, loops, or mutable C state. The visible register-field API covers the early SDMA0 engine-level control/status fields, UTCL1/XNACK/page fault related fields, SDMA performance counters, interrupt/IOV logs, and complete queue-context field layouts for `SDMA0_GFX`, `SDMA0_PAGE`, and `SDMA0_RLC0` through most of `SDMA0_RLC6`. The chunk ends inside the `SDMA0_RLC7_RB_CNTL` register group after several `__SHIFT` definitions and before the matching masks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The chunk contains 2,115 visible `#define` lines: 1 include-guard macro, 1,059 `__SHIFT` field-position macros, and 1,055 `_MASK` field-mask macros. The mask/shift imbalance is expected in this chunk because line 2603 cuts off mid-register at `SDMA0_RLC7_RB_CNTL`.
- Most values are 32-bit hexadecimal constants with an `L` suffix for masks, for example `SDMA0_GFX_RB_CNTL__RB_ENABLE_MASK 0x00000001L` and `SDMA0_RLC6_MIDCMD_CNTL__ALLOW_PREEMPT_MASK 0x00000100L`.
- Register comments such as `//SDMA0_GFX_RB_CNTL` group the following shift/mask macros. The file does not define register offsets; offsets are in the paired `gc_10_1_0_offset.h`.
- Some register comments intentionally have no visible field macros in this range, such as `SDMA0_GPU_IOV_VIOLATION_LOG`, `SDMA0_GFX_DOORBELL_LOG`, `SDMA0_PAGE_DOORBELL_LOG`, and the RLC doorbell-log comments. Those may be reserved/log registers or may be represented only by offsets/defaults in companion generated headers.

Major visible field families include:

- SDMA0 global controls: decode start, power-gating context, SDMA power/clock control, trap/interrupt enables, context switch/preempt controls, clock gating/chicken bits, memory power timing, and SDMA version/ID fields.
- Status and diagnostics: `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, EDC counters and clear bits, F32 control/counter, freeze/preempt status, atomic-return interrupt control, `SDMA0_INT_STATUS`, and GPU IOV violation-log fields.
- Addressing and memory layout: `SDMA0_GB_ADDR_CONFIG`, readback config, HBM page size, physical address low/high fields, tiling/hash configuration, hole address low/high fields, and aligned address fields where low bits are masked off.
- UTCL1 and VM fault handling: `SDMA0_UTCL1_CNTL`, watermarks, read/write status banks, invalidation registers, read/write XNACK registers, timeout fields, and page-fault address/status fields.
- Performance monitoring and credits: phase quantum registers, relaxed-ordering LUT, credit controls, perfmon control, perf counter select/result pairs, tag-delay range, and TLBI/GCR credit fields.
- SDMA queue-context templates: `SDMA0_GFX_*`, `SDMA0_PAGE_*`, and `SDMA0_RLC0_*` through `SDMA0_RLC6_*` expose repeated ring-buffer, indirect-buffer, doorbell, context-status, watermark, CSA, preempt, AQL, minor-pointer-update, and mid-command data/control fields.

## Control Flow

There is no runtime control flow inside this chunk. These macros influence control flow indirectly through AMDGPU and AMDKFD code that reads, writes, and updates MMIO registers.

The typical consuming flow is:

1. A GC 10.1.0 source file includes `gc/gc_10_1_0_offset.h` and this `gc/gc_10_1_0_sh_mask.h`.
2. Driver code selects an MMIO register offset such as `mmSDMA0_GFX_RB_CNTL` from the offset header.
3. It uses the field macros in this header to compose or extract bitfields, commonly with expressions shaped like `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD_MASK`, `REG_SET_FIELD`, or `REG_GET_FIELD`.
4. The resulting value is written to or read from the hardware through AMDGPU register access helpers.

This chunk therefore affects SDMA queue bring-up, queue halt/resume, VMID selection, ring size programming, writeback pointer setup, doorbell enable/capture handling, preemption, AQL mode, performance counter setup, XNACK/UTCL1 behavior, and interrupt/status interpretation. A wrong mask or shift compiles cleanly but can direct the consuming driver to set or read the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe hardware register field layout for SDMA0 and are compile-time data used by register access macros.
- Consumer-visible state includes SDMA power-gating state, clock-gating overrides, ring-buffer enable/size/swap/writeback settings, ring and IB base addresses, read/write pointers, doorbell offsets, context status bits, CSA addresses, preemption controls, AQL packet layout, mid-command save/restore data, performance counter selection/results, interrupt enables/status, UTCL1 invalidation and XNACK state, and EDC diagnostic counters.
- Several low-address fields have alignment encoded in the shift and mask, such as `*_ADDR_LO__ADDR__SHIFT 0x2` with `0xFFFFFFFCL` or `IB_BASE_LO__ADDR__SHIFT 0x5` with `0xFFFFFFE0L`. Consumers must not treat these as full unshifted addresses.
- Queue-context families repeat the same shape across `GFX`, `PAGE`, and `RLCn` queues. This regularity is part of the generated API and is likely used by table-driven initialization paths.

## Dependencies

- Companion generated headers in the same directory provide the rest of the register contract: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` for register offsets and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h` for reset/default values.
- Direct include consumers visible in this repository include `amdgpu/gfx_v10_0.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, and AMDKFD queue/MQD/packet manager files for v10 hardware.
- The macros depend on common AMDGPU register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, and MMIO read/write helpers. This header supplies only numeric field constants, not the helper implementations.
- Similar SDMA field definitions exist in neighboring generated headers for other ASIC/IP versions, such as `gc_10_3_0_sh_mask.h`, `sdma_4_4_0_sh_mask.h`, and `sdma0_4_2_sh_mask.h`. The matching GC 10.1.0 file must still be treated as the authoritative contract for this ASIC version.
- The generated mask names assume exact token-pasting compatibility with consumer code. Register and field spelling is a dependency, not just documentation.

## Risks And Invariants

- The central invariant is exact hardware-register-map fidelity. Changing a mask, shift, field name, or suffix can silently misprogram hardware or break token-pasting builds.
- Every complete field in a register normally has both a `__SHIFT` and a `_MASK` macro. Chunk-local validation must allow exceptions at line 2603 because `SDMA0_RLC7_RB_CNTL` starts here but its masks are outside the requested range.
- Mask and shift values must agree. For example a mask beginning at bit 12 must have the corresponding shift of `0xc`; mismatches would corrupt field packing/unpacking.
- Address fields with alignment shifts are easy to misuse. Writing raw byte addresses without applying the expected shift/mask convention can drop low bits or place high bits incorrectly.
- Queue families are highly repetitive. Copy/paste or generation errors between `GFX`, `PAGE`, and `RLC0`-`RLC6` would compile but bind a queue to the wrong field layout or omit queue-specific fields such as `SDMA0_GFX_CONTEXT_CNTL`.
- Full-width masks such as `0xFFFFFFFFL` are common and intentional for stream/data/counter/address fields. A validator should not flag them as overly broad without knowing the register semantics.
- Empty register comments may be intentional. The absence of masks for doorbell-log or violation-log comments in this chunk does not by itself prove a missing definition.
- The include guard opens in this chunk and closes far later in the 44,165-line file. This line range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The rest of `gc_10_1_0_sh_mask.h` after line 2603 contains the missing `SDMA0_RLC7_RB_CNTL` masks, the remainder of the RLC7 queue-context family, later SDMA and non-SDMA GC register fields, and the closing `#endif`.
- Whole-file API completeness cannot be established from this chunk because this is only the first slice of a much larger generated header.
- Register offsets and base indexes are not visible here and must be resolved from `gc_10_1_0_offset.h`.
- Default/reset values are not visible here and must be resolved from `gc_10_1_0_default.h`.
- The exact programming sequences that consume these masks are outside this chunk, primarily in AMDGPU GC/SDMA/GFXHUB and AMDKFD v10 queue-management sources.
- The upstream register database or generator that explains reserved fields, empty register comments, and ASIC-specific differences is not present in this chunk.
