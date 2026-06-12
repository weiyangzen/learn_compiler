# Chunk Research: chunk_a5fe524cbcce_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 24634-27053

## Scope

This chunk is a generated AMD GC 9.4.2 graphics-core register field header segment. It exports C preprocessor constants for bit shifts and masks; there are no functions, structs, runtime branches, loops, inline helpers, or direct MMIO accesses in this slice. The functional API is the macro namespace consumed by AMDGPU register-packing code.

The slice starts mid-definition with `SPI_WF_LIFETIME_STATUS_1__INT_SENT_MASK` after the rest of `SPI_WF_LIFETIME_STATUS_1` was defined in the previous chunk. It then completes many SPI register field groups, transitions through `// addressBlock: gc_spipdec`, enters `// addressBlock: gc_sqdec`, and ends inside `SQ_IMG_RSRC_WORD3` after only the `DST_SEL_X` and `DST_SEL_Y` shift definitions.

## API Surface

The exported naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible macro groups include:

- `SPI_WF_LIFETIME_STATUS_1` tail and `SPI_WF_LIFETIME_STATUS_2` through `SPI_WF_LIFETIME_STATUS_20`, exposing `MAX_CNT` and `INT_SENT` wavefront lifetime status fields.
- SPI load-balancer, CU mask, GDS credit, SX export/scoreboard, CSQ wavefront active status/count, per-CU wave accounting, and trap-screen address/minimum-GPR registers.
- `gc_spipdec` arbitration/debug/resource reservation registers, including `SPI_ARB_PRIORITY`, arbitration cycle controls, WCL pipe percentages, graphics-debug trap controls/data, compute queue reset, and `SPI_RESOURCE_RESERVE_CU_*` / `SPI_RESOURCE_RESERVE_EN_CU_*` for CU reservation.
- `gc_sqdec` top-level shader queue/configuration registers such as `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, random wave priority, register credits, FIFO sizing, DSM controls, runtime/debug status, memory base/config, timeout, shader-rate, interrupt, UTCL1, CGTS, and trap base/memory-address registers.
- SQC DSM and EDC/parity/error counter groups, including force-uncorrectable-error controls and counter/status fields.
- SQ indirect/debug/timestamp/command registers plus instruction-format field layouts for DS, EXP, FLAT, GLBL, INST, MIMG, MTBUF, MUBUF, SCRATCH, SMEM, SOP, VINTRP, VOP, VOP3P, MFMA, DPP, and SDWA encodings.
- SQ load-balancer counters and per-CU counter selectors.
- SQ thread-trace token word layouts for common, event, instruction, PC, userdata, issue, misc, perf, register, compute-register, timestamp, wave, and wave-start records.
- `SQ_WREXEC_EXEC_HI/LO` and the beginning of buffer/image resource descriptor word layouts: `SQ_BUF_RSRC_WORD0` through `SQ_BUF_RSRC_WORD3`, `SQ_IMG_RSRC_WORD0` through `SQ_IMG_RSRC_WORD2`, and the first two shift fields of `SQ_IMG_RSRC_WORD3`.

These field macros pair with register address/base-index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; for example, this chunk's `SPI_WF_LIFETIME_STATUS_2`, `SQ_CONFIG`, and `SQ_IMG_RSRC_WORD3` field macros correspond to `regSPI_WF_LIFETIME_STATUS_2`, `regSQ_CONFIG`, and `regSQ_IMG_RSRC_WORD3` in that offset header.

## Control Flow

There is no software control flow. The implied hardware programming/readback flow is driven by external AMDGPU code that combines these constants with register offsets:

1. Read SPI wavefront lifetime/status and CSQ active counters by masking status and count fields.
2. Configure SPI arbitration, WCL pipe distribution, graphics-debug trap behavior, compute queue reset, and CU reservation masks/enables.
3. Program SQ/SQC/LDS configuration, memory base/configuration, timeout, interrupt, cache/TLB, debug, and command registers.
4. Use DSM/EDC/parity counter masks to inspect or inject shader/SQC error state.
5. Decode SQ instruction and thread-trace records by applying the instruction/token word field masks to packed 16-bit or 32-bit words.
6. Pack SQ buffer and image resource descriptors from base address, stride, format, selector, VM, swizzle, size, and type fields.

Callers are expected to shift source values by `__SHIFT`, constrain them with the matching `_MASK`, and then write or compare the packed value through AMDGPU register helpers.

## State Represented

The SPI state represented here includes wavefront lifetime counters and interrupt-sent bits, load-balancer controls and counter data, CU selection masks, GDS data/command credits, export and scoreboard buffer sizes, CSQ active wave counts/events, trap-screen memory windows for pipes 0 and 1, arbitration priorities/cycles, workload pipe percentages, graphics-debug wave/trap controls, compute queue reset, and per-CU resource reservation state.

The SQ/SQC state includes shader core configuration, SQC cache and DSM controls, LDS limits, wave priority and register credits, FIFO sizes, runtime and global debug status, shared memory base/configuration, timeout configuration/status, shader-rate configuration, interrupt auto-mask/message/trap controls, UTCL1 controls/status, shader trap base/memory addresses, indirect register addressing, timestamps, host trap status, and command controls.

The error/debug state includes SQC and SQ EDC counters, SEC/DED counts, parity counter fields, force-uncorrectable-error bits, EDC info, and thread-trace token layouts. Several fields are status or counter fields and likely have read-only, clear-on-read, write-one-to-clear, or hardware-latched semantics that are not described by this generated header.

The instruction/resource descriptor state includes packed field definitions for shader instruction encodings, thread trace records, WREXEC execution addresses and memory attributes, buffer resource words, and image resource words. These fields describe binary layouts rather than driver-owned state objects.

## Dependencies

This header depends on surrounding generated GC 9.4.2 register headers for complete use:

- `gc_9_4_2_offset.h` supplies register addresses and base indices for the field macros in this chunk.
- Adjacent chunks in this same `gc_9_4_2_sh_mask.h` supply complete definitions for registers split by the requested line range.
- Driver code outside this file supplies helper macros/functions for read-modify-write, field packing, register access, and interpretation of enum values.

There are no C include dependencies visible inside the chunk itself. The file-level include guard and license are outside this line range.

## Risks

- Hardware ABI sensitivity: any incorrect shift or mask silently targets the wrong hardware bitfield and may corrupt scheduling, trap/debug behavior, CU reservation, cache/TLB configuration, shader execution, trace decoding, or resource descriptor packing.
- Boundary incompleteness: this chunk begins and ends inside register definitions, so a consumer reading only this slice would see incomplete `SPI_WF_LIFETIME_STATUS_1` and `SQ_IMG_RSRC_WORD3` definitions.
- Repetition risk: repeated families such as lifetime counters, CSQ active counters, CU reservation registers, SQC DSM variants, instruction encodings, and thread-trace token words are easy to damage with prefix/index copy mistakes.
- Packed-field width risk: many fields are narrow bit ranges, including 1-bit status/control flags, 4-bit selectors, 8-bit credits, 9-bit counts/events, 10/16/24/31/32-bit address or counter fields, and descriptor format/type fields. Callers must validate or mask values before packing.
- Access-semantics ambiguity: names such as `STATUS`, `COUNT`, `EVENTS`, `INT_SENT`, `RESET`, `CLEAR`, `ERROR`, `ACK`, `FORCE`, and EDC/FUE fields suggest special hardware read/write behavior that is not encoded in the macros.
- Descriptor/trace decoding risk: SQ instruction, resource, and thread-trace layouts must match firmware/hardware expectations exactly; changing them can break profiling, debugging, or shader resource interpretation without compile-time errors.

## Unresolved Cross-Chunk References

- Lines before 24634 contain the comment and remaining shift/mask macros for `SPI_WF_LIFETIME_STATUS_1`.
- Lines after 27053 complete `SQ_IMG_RSRC_WORD3`, including `DST_SEL_Z`, `DST_SEL_W`, `BASE_LEVEL`, `LAST_LEVEL`, `SW_MODE`, `TYPE`, and all matching masks.
- The complete image resource descriptor sequence continues after this chunk with later `SQ_IMG_RSRC_WORD*` registers.
- Register reset values, legal enum meanings, access permissions, write ordering, latch timing, and clear semantics are not visible in this chunk and require default headers, AMDGPU call sites, or hardware documentation.
