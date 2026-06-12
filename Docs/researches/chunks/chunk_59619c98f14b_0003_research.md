# Chunk Research: chunk_59619c98f14b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`
Line range: 5860-6114

## Scope

This chunk is the final slice of a generated AMD GC 11.0.0 register default-value header. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime branches.

The visible API surface is a set of `#define` macros named `ix*_DEFAULT`, each binding a GC register-name macro family to a 32-bit reset/default value. The slice begins inside the tail of a preceding GC/CAC lookup/performance-counter area, defines complete `secacind` and `grtavfsind` default blocks, defines the start and full visible extent of the `sqind` defaults, and then closes the file-level include guard with `#endif`.

## API Surface

The exported API is macro-only. Consumers include this header alongside `gc_11_0_0_offset.h` and `gc_11_0_0_sh_mask.h` so they can pair a register's address, field masks/shifts, and reset/default value.

Visible macro groups:

- Tail of the preceding address block: `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixFIXED_PATTERN_PERF_COUNTER_10_DEFAULT`, plus `ixHW_LUT_UPDATE_STATUS_DEFAULT`, all defaulting to `0x00000000`.
- `secacind`: `ixSE_CAC_ID_DEFAULT` is `0x00000000`; `ixSE_CAC_CNTL_DEFAULT` is `0x000000ff`.
- `grtavfsind`: `ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG194_DEFAULT`, covering offsets `0x0000` through `0x00c2` in the matching offset header. Most entries are zero, but several patterned and calibration-looking defaults are nonzero.
- `sqind`: SQ debug and wave-state defaults from `ixSQ_DEBUG_STS_LOCAL_DEFAULT` through `ixSQ_WAVE_EXEC_HI_DEFAULT`, all defaulting to `0x00000000`.

Notable `grtavfsind` default patterns:

- `RTAVFS_REG0`-`RTAVFS_REG4`: `0x01000000`.
- `RTAVFS_REG5`-`RTAVFS_REG31`: `0x00000000`.
- `RTAVFS_REG32`-`RTAVFS_REG42`: `0x000000ff`.
- `RTAVFS_REG43`: `0xcccdbcdd`; `RTAVFS_REG44`: `0x2587d190`; `RTAVFS_REG46`: `0x000211cd`; `RTAVFS_REG47`: `0x000af12c`; `RTAVFS_REG48`: `0x00000010`; `RTAVFS_REG51`: `0x00000008`.
- `RTAVFS_REG54`-`RTAVFS_REG72`: `0x01000000`; `RTAVFS_REG73`-`RTAVFS_REG79`: `0x00000100`.
- `RTAVFS_REG80`-`RTAVFS_REG101`: `0x01000000`; `RTAVFS_REG102`-`RTAVFS_REG108`: `0x00000100`.
- `RTAVFS_REG109`-`RTAVFS_REG111`: `0x01000000`; `RTAVFS_REG112`-`RTAVFS_REG114`: `0x00000100`; `RTAVFS_REG115`-`RTAVFS_REG117`: `0x01000000`.
- `RTAVFS_REG118`-`RTAVFS_REG188`: `0x00000000`; `RTAVFS_REG189`: `0x0007d12c`; `RTAVFS_REG193`: `0x00000001`; surrounding `REG190`-`REG192` and `REG194` are zero.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Finish the previous block's fixed-pattern performance-counter defaults.
2. Emit the `secacind` address block defaults.
3. Emit the full `grtavfsind` default table in increasing register-number order.
4. Emit the `sqind` defaults in the order used by the matching offset and shift/mask headers.
5. Close the include guard.

At runtime, these macros only affect behavior if included C code chooses to write, compare, or initialize hardware registers from the `_DEFAULT` values. The chunk itself performs no reads, writes, masking, or branching.

## State

The state represented here is hardware reset/default state, not mutable C state.

The `secacind` state appears to cover shader-engine CAC selection/control. The paired mask header shows `SE_CAC_ID` has `CAC_BLOCK_ID` and `CAC_SIGNAL_ID` fields, while `SE_CAC_CNTL` exposes a `CAC_THRESHOLD` field. This chunk sets the selected CAC ID to zero and the CAC threshold default to `0x00ff`.

The `grtavfsind` state is a dense RTAVFS register bank. The paired mask header identifies early fields as RTAVFS zone start/stop counts and zone enables. The nonzero patterns in this chunk look like generated hardware reset constants for zone counters, enable masks, thresholds, timing, and calibration/ripple-count related state, but this defaults header does not define units, legal values, or side effects.

The `sqind` state covers shader queue local debug and wave-context registers. Visible defaults zero debug status/control, active/idle wave slots, wave mode/status/trap status, allocation state, PC, scratch, HW IDs, POPS/scheduling state, instruction-buffer status, shader cycles, TTMP registers, `M0`, and `EXEC_LO/EXEC_HI`.

## Dependencies

The chunk depends on the enclosing header's include guard and generated-register naming conventions outside the range. It closes the file with `#endif` at line 6114, so the corresponding `#ifndef`/`#define` are earlier in the file.

Register addresses are external. The matching `gc_11_0_0_offset.h` defines:

- `ixSE_CAC_ID` and `ixSE_CAC_CNTL` at `secacind` offsets `0x0000` and `0x0001`.
- `ixRTAVFS_REG0` through `ixRTAVFS_REG194` at `grtavfsind` offsets `0x0000` through `0x00c2`.
- `ixSQ_DEBUG_STS_LOCAL` through `ixSQ_WAVE_EXEC_HI` in `sqind`, including `ixSQ_WAVE_TTMP0`, `ixSQ_WAVE_TTMP1`, `ixSQ_WAVE_TTMP3`-`ixSQ_WAVE_TTMP15`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_EXEC_LO/HI`.

Field meanings are external. The matching `gc_11_0_0_sh_mask.h` defines field masks/shifts for these registers, including `RTAVFSZONE*` fields, `RTAVFSRIPPLECNTREAD`, SQ busy/status fields, wave mode/status/trap fields, allocation fields, PC/scratch/HW-ID fields, TTMP full-width data fields, `M0`, and `EXEC_LO/HI`.

Known C translation units that include this default header include `amdgpu/mes_v11_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/mes_v12_1.c`, `amdgpu/sdma_v6_0.c`, and `amdgpu/gfxhub_v3_0.c`. This chunk alone does not show whether the specific macros in this line range are referenced directly by those consumers.

## Risks

- Boundary risk: lines 5860-5865 are the tail of a prior address block. The chunk does not show the block label or defaults for `FIXED_PATTERN_PERF_COUNTER_1`-`5`, so any grouped interpretation needs the previous chunk.
- File-end risk: line 6114 closes the include guard. Any merged per-file report must account for this chunk as the epilogue of the header.
- Generated-header drift risk: these default macros must stay synchronized with the paired offset and mask headers. A mismatched default can compile cleanly while causing wrong hardware initialization or diagnostics.
- Hardware-semantic risk: nonzero RTAVFS constants such as `0xcccdbcdd`, `0x2587d190`, `0x000211cd`, `0x000af12c`, and `0x0007d12c` are opaque in this header. The file does not identify whether they are calibration coefficients, timing counters, enable maps, or fuse-derived reset values.
- Variant risk: similar macro names exist in other GC generation default headers with different values. For example, visible cross-version defaults show `ixSE_CAC_CNTL_DEFAULT` as `0x000001fe` in some older GC headers while this chunk uses `0x000000ff`; consumers must include the ASIC-matched header.
- Sequence risk: the SQ TTMP defaults are not a contiguous `TTMP0`-`TTMP15` list. `SQ_WAVE_TTMP2` is absent from this GC 11.0.0 default slice and also absent from the matching GC 11.0.0 offset/mask header search, so downstream code should not assume a dense TTMP register sequence from these macros.
- Read/write risk: the `sqind` registers include status and debug-oriented wave-context state. This default header does not say which registers are read-only, write-only, indexed, self-clearing, or sensitive to active wave/debug selection.

## Unresolved Cross-Chunk References

- Previous chunk: the address block containing `ixFIXED_PATTERN_PERF_COUNTER_6_DEFAULT` through `ixHW_LUT_UPDATE_STATUS_DEFAULT` starts before line 5860, as do defaults for counters 1-5.
- Previous/file-level context: the include guard and any generated metadata are before this range; this chunk only shows the final `#endif`.
- External register context: consumers need `gc_11_0_0_offset.h` for register indices and `gc_11_0_0_sh_mask.h` for field layout. This chunk has values only.
- External driver context: direct read/write call sites for these exact defaults are not visible in this header. The including AMDGPU modules provide integration context, but this chunk does not show whether each default is used for programming, validation, reset comparison, or unused generated coverage.
- Hardware documentation context: RTAVFS field units, legal ranges, and side effects remain unresolved from this chunk.
