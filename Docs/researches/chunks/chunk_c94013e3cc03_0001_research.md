# Chunk Research: chunk_c94013e3cc03_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 1-2411

## Scope

This chunk is the opening slice of the generated AMD GC 9.4.3 register shift/mask header. It contains the license comment, include guard start, address-block comments, and preprocessor constants only. There are no C functions, structs, enums, storage definitions, inline helpers, branches, loops, or executable statements in this range.

The visible API surface is 2,173 `#define` entries. The naming convention is the generated AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the low bit position of a field, and `REGISTER__FIELD_MASK` gives the packed mask for that field. Consumers combine these field constants with matching register address macros from `gc_9_4_3_offset.h`.

## APIs And Data Defined

The chunk defines field metadata across four GC address blocks:

- `xcd0_gc_grbmdec`: graphics register bus manager fields for global status, per-shader-engine status, soft reset, read/write/IOV/RSMU error capture, trap registers, graphics queue selection, RSMU/IH credit configuration, UTCL2 invalidation ranges, scratch registers, fence ranges, power-control request halt bits, and async VF violation data.
- `xcd0_gc_cpdec`: command processor fields for CPC/CPF debug selectors, CPC/CPF/CP busy and stalled status, GRBM free-count readbacks, MEC control and instruction/header dumps, scratch-index/data access, halt hysteresis, CE/DE comparison counters, ring and queue read/write pointer state, ROQ/STQ/MEQ/CEQ thresholds and availability, command-index/data access, interrupt/debug control, and privileged-violation address capture.
- `xcd0_gc_padec`: primitive assembler, scan converter, vertex grouper/tessellator, input assembler, and work distributor fields. Visible groups include VGT DMA/FIFO/cache/reset/debug controls, IA/VGT/WD busy status, primitive and shader-array configuration, WD/IA UTCL1 controls and status, VGT system/wave limits, DMA primitive/control fields, WD buffer resources, PA clip/setup/scan-converter status and enhancement registers, binner event/performance controls, PA UTCL1 controls, and tile-steering override fields.
- `xcd0_gc_sqdec`: shader queue fields starting at `SQ_CONFIG` and ending mid-register in `SQ_UTCL1_CNTL2`. Visible groups cover SQ/SQC/LDS configuration, random wave priority, register credits, FIFO sizes, DSM/error-injection controls, runtime config, global debug status, shader memory bases/config, timeout config/status, MFMA port-D read config, shader clock/cache gating, shader-rate config, interrupt auto-mask/message control, debug perfcount trap, and SQ UTCL1 controls.

The first lines also define the include guard `_gc_9_4_3_SH_MASK_HEADER`, making this chunk responsible for the header's one-time inclusion boundary. The closing `#endif` is outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at lines 23-24.

Runtime control flow is indirect and lives in consumers:

1. GC 9.4.3 driver code includes `gc_9_4_3_offset.h` for register addresses and this header for bit fields.
2. Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32`, and `WREG32` use the generated names to construct or decode 32-bit MMIO values.
3. The resulting values are written to or read from hardware registers to poll idle state, halt engines, program debug/status controls, manage VM invalidation controls, or inspect error/status fields.

The field constants in this chunk therefore participate in hardware programming sequences, but the chunk itself does not sequence any operations, enforce delays, take locks, poll status, or handle errors.

## State And Data Effects

This header slice has no local mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- GRBM fields expose global and per-SE busy/clean status, CP/RLC/GFX/CPC/CPF/CPG reset bits, read/write/IOV violation latches, trap matching data, scratch registers, queue selection fields, and power/UTCL2 controls.
- CP fields describe command submission and queue machinery state: MEC/CPC/CPF/CP busy/stall bits, ring/ROQ/STQ/MEQ/CEQ pointer and capacity counters, command-indexed debug access, parser halt/step/reset bits, and privileged violation reporting.
- PA/VGT/IA/WD fields describe frontend graphics state: primitive setup, DMA control, input-assembler and work-distributor busy state, UTCL1 fault/retry/PRT status, binner event encoding, scan-converter optimization controls, and tile steering.
- SQ fields describe shader-core configuration and diagnostics: SQC cache sizing/behavior, LDS reporting/clock gating, SQ register credits/FIFO sizing, DSM injection controls, timeout status, shader memory addressing, shader rate controls, interrupt masking, and SQ UTCL1 invalidation/cache behavior.

Incorrect constants do not corrupt memory inside this header, but they can cause consumers to set, clear, or test the wrong hardware bits. That can lead to failed idle detection, incorrect reset sequencing, lost error reporting, broken queue debug access, invalid VM/TLB behavior, or misconfigured graphics/shader pipeline controls.

## Dependencies

- The direct matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; it supplies `mm...` address macros for the field names in this file.
- Direct consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`.
- Common AMDGPU register helpers and token-pasting field helpers depend on exact macro spellings. The `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms are part of the source API, not just comments.
- The numeric values are generated ASIC contract data. Similar macro families exist in other GC-generation headers, but GC 9.4.3 values must stay synchronized with this ASIC's offset header and hardware register database.
- Many fields describe cross-block hardware interactions, such as GRBM status bits reporting CP/CPF/CPC/CPG/PA/SQ activity, PA binner event encodings naming CP/SQ/DB/CB events, and UTCL1/UTCL2 invalidation bits shared with VM/cache programming paths. The sequencing rules for those interactions are outside this macro file.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently target an unrelated register field while still compiling cleanly.
- Macro spelling is an API. Renaming a field or register breaks token-pasting consumers and generated register tables even if the numeric value remains correct.
- The shift/mask pairs must stay consistent: each field's mask must cover the bit range implied by its shift and width. Full-width masks such as `0xFFFFFFFFL` are valid payload fields and should not be narrowed by cleanup.
- The file is generated-style data. Manual edits risk divergence from AMD's register database, the matching offset header, and related GC generation headers.
- Status and reset fields are high risk because consumers use them in idle polling and recovery paths. For example, GRBM busy masks gate reset decisions, and `CP_ME_CNTL` halt/step/reset masks control command-processor engines.
- Repeated or parallel register families must remain aligned. Examples include `GRBM_STATUS_SE0` through `SE3`, scratch registers 0-7, fence ranges 0-1, CP ring pointer families, ROQ/CEQ status families, and many PA/SQ UTCL1 controls.
- Several fields are diagnostic, privileged, or virtualization related, including read/write/IOV error latches, VFID/VMID fields, TMZ/secure-write violation bits, trap registers, privileged violation address, and async VF violation data. Wrong masks can hide or misreport isolation/security faults.
- Some visible field names include reserved, obsolete, spare, chicken-bit, and debug controls. Their names do not imply they are safe to ignore; consumers may depend on exact values for silicon workarounds or debug paths.

## Unresolved Cross-Chunk References

- This range opens the file-level include guard but does not include the closing `#endif`, which appears later in the same header.
- The chunk ends inside `SQ_UTCL1_CNTL2`: shifts and early masks are visible through `SQ_UTCL1_CNTL2__FORCE_SNOOP_MASK` at line 2411, while `FORCE_GPUVM_INV_ACK_MASK`, `RETRY_TIMER_MASK`, `FORCE_FRAG_2M_TO_64K_MASK`, and `PREFETCH_PAGE_MASK` are immediately after this chunk.
- Later SQ registers beginning with `SQ_UTCL1_STATUS` and `SQ_FED_INTERRUPT_STATUS` are outside the range, so the SQ block is incomplete here.
- Absolute MMIO addresses and base-index information are not present in this chunk; they require `gc_9_4_3_offset.h`.
- The actual programming paths for GRBM idle checks, CP halt/reset, queue management, binner events, UTCL1/UTCL2 invalidation, shader configuration, and virtualization/error handling live in consumer C files and hardware documentation, not in this header slice.
