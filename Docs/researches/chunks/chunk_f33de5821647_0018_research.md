# Chunk Research: chunk_f33de5821647_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 42422-44690

## Scope

This chunk is the final slice of the GC 11.0.3 shader-mask header. It contains C preprocessor constants only: 1,846 `#define` entries arranged as 923 `__SHIFT`/`_MASK` field pairs, plus address-block comments and the closing `#endif`. There are no functions, structs, enums, or executable statements in this chunk.

The macros form a register-field API for AMD GC hardware access code. Callers combine these constants with register values from companion offset/header files to extract or set bitfields by masking and shifting.

## APIs And Register Groups

The visible API surface is a set of globally named macros following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major groups in this range:

- `GFX_IMU_*`: graphics IMU/RLC RAM, fence, core, reset, isolation, timer, fuse, D-RAM/I-RAM, bootloader, and interrupt gasket fields.
- `GC_CAC_*` under `gccacind`: CAC block/signal selector, CAC threshold, and 32-bit accumulator readouts for CP, EA, UTCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, RLC, and ATCL2 sub-blocks.
- LUT/performance fields: `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_*_LUT_*`, `FIXED_PATTERN_PERF_COUNTER_*`, and `HW_LUT_UPDATE_STATUS`.
- `SE_CAC_*` under `secacind`: shader-engine CAC selector and threshold fields.
- `RTAVFS_REG0` through `RTAVFS_REG194` under `grtavfsind`: real-time AVFS zones, enable masks, VF frequency/voltage codes, CPO average dividers, FSM timing counters, PI/binary-search controls, CPO start/stop/ripple counters, override controls, state/status, and readback fields.
- `SQ_*` under `sqind`: SQ debug status/control and wave state registers, including wave mode, status, trap status, allocation, instruction-buffer counters, PC, scratch, hardware identity, POPS packer, scheduling mode, TTMP registers, M0, and EXEC masks.

Several fields are full 32-bit pass-through masks (`0xFFFFFFFFL`) for RAM data, accumulator values, TTMP values, EXEC halves, and generic data/readback registers. Others pack multiple narrow fields into one 32-bit register, often with repeated patterns across numbered registers.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution. The closing `#endif` at the end of the range terminates the include guard opened earlier in the file, so this chunk is also responsible for closing the header's preprocessing scope.

Hardware-visible control semantics are implied by field names rather than implemented here:

- IMU controls expose reset, stall, debug, power-ok, isolation, VDCI reset, timer start/clear/count/interrupt, fence, bootloader address, and RAM access bits.
- CAC and LUT fields expose counters and update status used by performance/power-management flows.
- RTAVFS fields expose AVFS state-machine configuration, stop points, override selectors, voltage/frequency code paths, CPO counters, and status/error fields.
- SQ fields expose debug busy state, wave residency, wave execution/trap state, allocation state, program counter, scratch, and queue/hardware identity.

Any sequencing rules for using these fields live in driver code or hardware documentation outside this chunk.

## State

The chunk declares no C storage. Its state model is the external GPU register state represented by the bit definitions:

- `GFX_IMU_CORE_STATUS`, `GFX_IMU_GFX_IH_GASKET_CTRL`, `HW_LUT_UPDATE_STATUS`, `RTAVFS_REG121`, `RTAVFS_REG189`, `RTAVFS_REG193`, `RTAVFS_REG194`, and `SQ_DEBUG_STS_LOCAL` are status/readback-oriented groups.
- `GFX_IMU_CORE_CTRL`, reset/isolation registers, timer controls, `GC_CAC_CNTL`, `SE_CAC_CNTL`, LUT tables, and many `RTAVFS_REG*` controls are configuration/control-oriented groups.
- `SQ_WAVE_*` macros describe per-wave architectural/debug state, including trap status, execution masks, temporary trap registers, M0, PC, LDS/VGPR allocation, counters, and hardware identifiers.

Because these macros do not encode access type, reset value, side effects, or locking requirements, users must rely on companion register definitions and higher-level driver logic for safe reads/writes.

## Dependencies

Direct dependencies are minimal: this header fragment depends only on the C preprocessor and the include guard context defined earlier in `gc_11_0_3_sh_mask.h`.

Practical dependencies are external:

- Companion GC 11.0.3 register offset headers map register names to MMIO/indirect addresses.
- AMDGPU register access helpers are expected to use these masks with read/modify/write operations.
- The address-block comments (`gc_gfx_imu_gfx_imu_pspdec`, `gccacind`, `secacind`, `grtavfsind`, `sqind`) imply indirect addressing domains whose selector/index setup is handled elsewhere.
- Hardware documentation or generated source metadata is needed to know allowed values for multi-bit fields, write permissions, and side effects.

## Risks

- Header is generated-style and very large; manual edits risk introducing mismatched shift/mask pairs that compile cleanly but corrupt register programming.
- Many masks are full-width or reserved-field masks. Blind writes using these constants can accidentally alter reserved or write-sensitive bits if callers do not preserve existing register values.
- Several field names imply debug, reset, isolation, bootloader, AVFS, and trap controls. Misuse can hang GPU blocks, perturb power-management state, or break wave debugging.
- Numbered series are easy to index incorrectly. Examples include RTAVFS CPO counters, LUT pattern slots, CAC accumulators, timer instances, and SQ TTMP registers.
- The chunk does not state whether registers are MMIO, indirect, read-only, write-only, write-one-to-clear, or latched; that ambiguity must be resolved by surrounding register access code.
- `RTAVFS_REG188` is not present in the visible numbered sequence, and `GFX_IMU_TIMER*_CMP2` is absent while `CMP0`, `CMP1`, and `CMP3` are present. These may be intentional hardware holes, but cross-checking against the generated source is needed before assuming contiguous tables.

## Unresolved Cross-Chunk References

- The chunk starts at `GFX_IMU_RLC_RAM_ADDR_LOW`; `GFX_IMU_RLC_RAM_ADDR_HIGH` and earlier related RLC RAM/index definitions are immediately before this range and are needed for the complete RAM-address access story.
- The include guard opening, file-level provenance, licensing, and any generated-header warnings are outside this range.
- Register address definitions are not in this chunk, so these masks cannot be tied to concrete offsets here.
- Allowed enum values for fields such as RTAVFS zones, voltage codes, CPO dividers, SQ trap exception bits, scheduler dependency mode, and LUT pattern encodings are not visible here.
- The closing `#endif` confirms this is the final chunk of the file; downstream merged research should connect this tail section to the earlier chunks that define preceding GC, GFX, and SQ register masks.
