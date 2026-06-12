# Chunk Research: chunk_1c5d7b7c777a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 2412-4808

## Scope

This chunk covers a middle slice of the generated GC 9.4.3 shader/register mask header. It is a C preprocessor API surface, not executable driver code. The slice contains `#define` constants for bit shifts and masks used to pack, unpack, and test fields in AMD GPU register values.

The range starts inside the `SQ_UTCL1_CNTL2` register block at mask definitions for GPUVM invalidate acknowledgement, retry timer, fragmentation, and prefetch-page fields. It then covers complete `SQ`, `SQC`, `LDS`, `SP0`, `SP1`, `SX`, and `SPI` register-field blocks through the first `SPI_CSQ_WF_ACTIVE_COUNT_6__COUNT__SHIFT` definition. The chunk therefore has partial context at both boundaries.

There are 2,181 macro definitions in this line range: 1,089 `__SHIFT` definitions and 1,092 `_MASK` definitions. By prefix, the slice is dominated by `SQ` shader-queue fields, followed by `SQC` shader-cache fields and `SPI` shader-processor-input fields.

## APIs And Register Surface

The visible API pattern is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the mask for that field within a 32-bit register value.
- Callers use these macros directly with shifts, bitwise masks, or helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()`.

Major register families in this chunk include:

- `SQ_UTCL1_STATUS`, `SQC_ICACHE_UTCL1_*`, and `SQC_DCACHE_UTCL1_*`: status and control fields for shader and shader-cache UTCL1 interactions, including detected faults/retries/PRT events, invalidate controls, request modes, client IDs, ATC behavior, XNACK behavior, queue modes, and probe status.
- `SQ_FED_INTERRUPT_STATUS`, `SQ_HOSTTRAP_STATUS`, `SQ_CMD`, `SQ_IND_INDEX`, and `SQ_IND_DATA`: fields used for shader interrupt status, host trap status, wave/SIMD/thread indirect indexing, and command construction.
- `SQ_CONFIG1`, `SQ_CGTS_CONFIG`, `SQ_DEBUG`, `SQ_DEBUG_FOR_INTERNAL_CTRL`, and `SQ_PERF_SNAPSHOT_CTRL`: configuration, debug, clock/power/perf, and snapshot-control fields. These include many `DISABLE_*` and `ENABLE_*` toggles affecting co-execution, MGCG, XNACK retry checks, VGPR behavior, snapshot traps, and DED halt behavior.
- `SQC_DSM_CNTL*`, `SQC_EDC_*`, `SQ_EDC_*`, `LDS_*_ERR_STATUS_*`, `SP0_*_ERR_STATUS_*`, and `SP1_*_ERR_STATUS_*`: diagnostic/error-injection and EDC reporting masks for instruction/data cache structures, LDS, and shader processors. Fields describe UE/CE/DED/SEC/FUE status, block IDs, syndrome values, memory IDs, bank/group IDs, and error-injection selection.
- `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_INST`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SCRATCH_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_V*`: instruction-token decode fields for shader instruction categories. Most expose `ENCODING`, source/destination selectors, opcodes, literal constants, addresses, data lanes, or instruction modifiers.
- `SQ_THREAD_TRACE_WORD_*`: token layouts for thread-trace records, including common token fields, events, instruction records, program-counter halves, user-data halves, issue bundles, misc/perf records, register records, timestamp halves, wave records, and wave-start metadata.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, and `SQ_M0_GPR_IDX_WORD`: packed resource descriptor and scratch-register fields, including base addresses, stride, format, cache policy, type, swizzle, dimensions, hash fields, LOD/border/filter controls, and resource-level values.
- `SX_DEBUG_BUSY` and `SX_DEBUG_1`: shader export/backend debug fields in the `xcd0_gc_shsdec` address block that begins inside this chunk.
- `SPI_*`: shader processor input fields for PS wave limits, phase, debug reads, DSM/EDC control, UE/CE error statuses, debug busy flags, PS CU enable masks, waveform lifetime counters/status, light-busy counters, CU masks, GDS credits, export/scoreboard buffer sizes, and CSQ active-wave counters.

## Control Flow

There is no executable control flow in this header. The operational flow is indirect and compile-time:

1. A GC 9.4.3 driver source includes `gc_9_4_3_offset.h` for register addresses and this header for bit-field layout.
2. Driver code reads or constructs a 32-bit register value.
3. The code uses these `__SHIFT` and `_MASK` constants, either manually or through `REG_SET_FIELD()`/`REG_GET_FIELD()`, to write or inspect individual fields.
4. The resulting value is passed to the SOC15 register access helpers for the selected GC/XCC instance.

This split matters because the masks in this file are meaningful only when paired with the correct GC 9.4.3 register address macros from the companion offset header. For example, `SQ_IND_INDEX__WAVE_ID__SHIFT` and related fields are used by `gfx_v9_4_3.c` when selecting wave/SIMD/thread state through the SQ indirect index/data registers, while the actual register addresses are supplied separately.

## State And Invariants

- The file encodes hardware register layout state for the GC 9.4.3 ASIC family. These values are effectively a hardware ABI between driver code and GPU registers.
- All visible field masks are 32-bit constants, usually with an `L` suffix. Some masks are narrow 16-bit-style values for trace words or subword status fields, while others span full 32-bit words such as `DATA`, `TIME`, or `ENCODING`.
- For a given field, the mask must correspond to the same bit range as the shift. A mismatch would silently corrupt register programming or status decoding.
- The register comments define logical grouping. The preprocessor itself does not enforce register boundaries, field widths, access permissions, or reset values.
- Repeated numbered families are intentionally separate registers or record words, not duplicates to collapse. Examples include `SPI_WF_LIFETIME_LIMIT_0` through `_9`, `SPI_WF_LIFETIME_STATUS_0` through `_20`, `SPI_CSQ_WF_ACTIVE_COUNT_0` through the partial `_6` block, and the split resource/trace word families.
- Several blocks describe diagnostic, debug, error-injection, or EDC behavior. These macros may be compiled into debug, recovery, perf, KFD, or RAS paths even when not heavily referenced in the immediately adjacent GC 9.4.3 C file.

## Dependencies

- Included by GC 9.4.3-specific driver sources: `amdgpu/gfx_v9_4_3.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `amdkfd/kfd_device_queue_manager_v9.c`.
- Depends conceptually on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`, which supplies the corresponding `reg*` address and base-index macros.
- Depends on SOC15 register access and bitfield helpers, especially `REG_SET_FIELD()` and `REG_GET_FIELD()`, which expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Shares many register-family names with other generated AMD ASIC headers such as GC 9.0, 9.1, 9.4.2, 10.x, 11.x, and 12.x. Similar names do not guarantee identical masks; this GC 9.4.3 slice has ASIC-specific widths in places such as CSQ active-wave counters.
- The chunk relies on generated hardware XML/register specifications outside this repository slice; no source generator or authoritative register spec is visible in these lines.

## Risks

- Manual edits are high risk. A single wrong mask or shift can change hardware programming, status decoding, debug output, wave inspection, or error handling without compiler warnings.
- The line range starts mid-register. The `SQ_UTCL1_CNTL2` shifts and earlier masks are in the previous chunk, so this chunk alone cannot validate that register's full field layout.
- The range ends mid-register at `SPI_CSQ_WF_ACTIVE_COUNT_6__COUNT__SHIFT`; the matching `EVENTS` shift and both masks are outside this chunk. Any per-file summary must merge the next chunk before describing that block as complete.
- Register names are reused across ASIC generations. Copying values from another `*_sh_mask.h` file can be incorrect even when the macro names match.
- Some macros expose controls with strong side effects, including cache/TLB behavior, GPUVM invalidation, EDC disable/injection, trap/debug control, SQ command dispatch, and CU enable masks. Incorrect field use can cause hangs, missed faults, false RAS reports, or incorrect wave-state reads.
- Many fields are only layout declarations, not semantic documentation. Names such as `SPARE`, `UNUSED`, `RESERVED`, `DATA`, `HASH`, or `TYPE` need hardware-spec context before changing driver behavior based on them.
- The chunk includes packed instruction and trace-token decoders. Width changes here can break tooling that interprets shader traces or instruction words, even if ordinary register initialization paths still compile.

## Unresolved Cross-Chunk References

- Lines before 2412 contain the beginning of `SQ_UTCL1_CNTL2`, including the register comment, all shifts, and earlier masks. Full validation of `SQ_UTCL1_CNTL2` requires the previous chunk.
- Lines after 4808 complete `SPI_CSQ_WF_ACTIVE_COUNT_6` and continue with later SPI register families. Full validation of CSQ active-count registers requires the next chunk.
- The companion `gc_9_4_3_offset.h` file is required to map these bit fields to concrete register addresses and address blocks.
- Runtime meaning depends on users in `gfx_v9_4_3.c`, `gfxhub_v1_2.c`, KFD queue-management code, RAS/debug paths, and SOC15 access helpers. This chunk exposes the macros but not the code paths that choose values or perform MMIO.
- Hardware reset values, access permissions, write-one-to-clear semantics, and field enumerations are not present in this chunk and must be resolved from generated defaults, enum headers, register specs, or adjacent driver code.
