# Chunk Research: chunk_84c439242faf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`
Line range: 7414-7687

## Scope

This chunk is the final segment of the generated AMD GC 9.4.2 register-offset header. It contains only preprocessor `#define` constants and address-block comments. There are no C functions, structs, enums, local includes, runtime branches, or executable statements in this range.

The range starts in the middle of the `gccacind` indirect CAC register block, after earlier GC CAC control and weight offsets. It then defines the tail of `gccacind`, the complete small `secacind` block, the visible `sqind` wave/debug offsets, and the closing `#endif` for the file include guard.

## APIs And Definitions

The public API is a set of generated indirect-register offset macros:

- `ixGC_CAC_*` macros for graphics core CAC/DIDT/power instrumentation and throttle pattern registers in the `gccacind` block.
- `ixSE_CAC_*` macros for shader-engine CAC control/override registers in `secacind`.
- `ixSQ_*` macros for shader queue wave debug/status registers in `sqind`.
- No matching `_BASE_IDX` macros are defined for these indirect `ix...` entries in this chunk; access is through separate indirect index/data registers defined elsewhere in the same offset header.

Major macro families visible here:

- GC CAC weight offsets for SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker.
- GC CAC accumulator offsets for BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, EA, RMI, SQ lower/upper pairs, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker.
- GC CAC override offsets such as `ixGC_CAC_OVRD_EA`, `ixGC_CAC_OVRD_RMI`, `ixGC_CAC_OVRD_BCI`, `ixGC_CAC_OVRD_CB`, `ixGC_CAC_OVRD_CP`, `ixGC_CAC_OVRD_DB`, `ixGC_CAC_OVRD_GDS`, `ixGC_CAC_OVRD_IA`, `ixGC_CAC_OVRD_LDS`, `ixGC_CAC_OVRD_PA`, `ixGC_CAC_OVRD_PC`, `ixGC_CAC_OVRD_SC`, `ixGC_CAC_OVRD_SPI`, `ixGC_CAC_OVRD_CU`, `ixGC_CAC_OVRD_SQ`, `ixGC_CAC_OVRD_SX`, `ixGC_CAC_OVRD_SXRB`, `ixGC_CAC_OVRD_TA`, `ixGC_CAC_OVRD_TCC`, `ixGC_CAC_OVRD_TCP`, `ixGC_CAC_OVRD_TD`, `ixGC_CAC_OVRD_VGT`, `ixGC_CAC_OVRD_WD`, `ixGC_CAC_OVRD_UTCL2_ROUTER`, `ixGC_CAC_OVRD_UTCL2_VML2`, and `ixGC_CAC_OVRD_UTCL2_WALKER`.
- Stall/throttle pattern offsets for EDC, PCC, power brake, and fixed-pattern performance counters, including `ixPWRBRK_STALL_PATTERN_CTRL`.
- SE CAC offsets `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`.
- SQ wave offsets for status, mode, trap status, hardware ID, allocation state, instruction buffer state, PC, instruction dwords, temporary registers, `M0`, `EXEC`, and interrupt-word aliases.

## Control Flow

There is no direct control flow in this header chunk. The constants participate in runtime paths when other code writes an indirect-index register with one of these offsets, then reads or writes the paired indirect-data register.

Visible GC 9.4.2 consumers include:

- `gfx_v9_4_2_set_power_brake_sequence()` writes `ixPWRBRK_STALL_PATTERN_CTRL` to `regGC_CAC_IND_INDEX`, composes a `PWRBRK_STALL_PATTERN_CTRL` field value, then writes it through `regGC_CAC_IND_DATA`.
- `wave_read_ind()` in `gfx_v9_4_2.c` takes an `ixSQ_WAVE_*` address, packs it into `regSQ_IND_INDEX` with wave and SIMD selectors plus `SQ_IND_INDEX__FORCE_READ_MASK`, and returns `regSQ_IND_DATA`.
- `gfx_v9_4_2_log_cu_timeout_status()` calls `wave_read_ind()` with `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_INST_DW0`, `ixSQ_WAVE_INST_DW1`, and `ixSQ_WAVE_IB_STS` to log timed-out wave state.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- `ixGC_CAC_*` values identify indirect CAC registers that can control or report graphics core activity-counting, weighting, accumulator, override, stall-pattern, throttle, and fixed-pattern counter state.
- `ixSE_CAC_*` values identify shader-engine CAC control and override state.
- `ixSQ_WAVE_*` values identify per-wave SQ state, including current PC, execution mask, instruction words, trap/status fields, register allocation metadata, temporary registers, and instruction-buffer debug/status fields.
- Several macro groups represent multi-register values. SQ accumulator lower/upper pairs and wave PC/EXEC/instruction low/high pairs require consumers to combine two 32-bit reads in the correct order.
- The SQ interrupt-word macros at lines 7677-7684 intentionally alias the same offset `0x20c0` under AUTO/CMN/WAVE and high/low/context-ID names; field interpretation is resolved by sibling mask/shift definitions and consumer semantics.

## Dependencies

- Direct includers of `gc_9_4_2_offset.h` visible in this repository are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.
- Bitfield layouts for the registers in this chunk are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`.
- CAC indirect access depends on `regGC_CAC_IND_INDEX` and `regGC_CAC_IND_DATA`, defined earlier in the same offset header, plus SOC15 register access helpers such as `WREG32_SOC15`.
- SQ indirect access depends on `regSQ_IND_INDEX`, `regSQ_IND_DATA`, `SQ_IND_INDEX__*` shift/mask macros, and the selected SE/SH/SIMD/wave context in the calling code.
- These offsets are generated ASIC ABI data. Their authoritative source is outside this chunk, likely AMD's register database or generation pipeline.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. Any changed offset can silently redirect indirect reads or writes to the wrong hardware register while still compiling.
- The chunk starts after the beginning of `gccacind`, so the complete CAC block requires the previous lines for control registers and early weight definitions.
- Indirect register offsets are not normal MMIO addresses. Treating `ix...` values as direct `reg...` offsets would access the wrong address path.
- Repeated accumulator and weight families are vulnerable to generated-table or manual copy drift. Counted suffixes are not always contiguous across the whole numeric space, so gaps should not be normalized without hardware documentation.
- Several aliases intentionally share one value, especially the SQ interrupt-word macros at `0x20c0`. Deduplicating them would remove semantic names used by different consumers or field views.
- Wave-state reads are context-sensitive. Consumers must select the intended shader/SIMD/wave and use the matching SQ indirect index packing; the offset macro alone does not identify a complete hardware instance.
- The visible `ixSQ_WAVE_TTMP*` sequence skips `TTMP2` in this ASIC header. That may be intentional for GC 9.4.2 and should be verified against the generated source before assuming an omission.

## Unresolved Cross-Chunk References

- Earlier lines contain the include guard opening, direct MMIO register offsets, `regGC_CAC_IND_INDEX`, `regGC_CAC_IND_DATA`, `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and the beginning of the `gccacind` block.
- Sibling `gc_9_4_2_sh_mask.h` lines define the fields for `GC_CAC_*`, `SE_CAC_*`, `SQ_IND_INDEX`, `SQ_IND_DATA`, and `SQ_WAVE_*` registers; this chunk only supplies offsets.
- Runtime semantics for CAC weights, accumulator reset/clear behavior, override programming, throttle patterns, and fixed-pattern performance counters require the AMDGPU power/gfx code and hardware documentation outside this line range.
- The full consumer set cannot be proven from this chunk alone because many macro names are shared across ASIC-specific headers; include selection determines which generated offset value is active in each translation unit.
