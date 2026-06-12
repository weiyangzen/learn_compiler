# Chunk Research: chunk_c11b71415112_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 19168-20836

## Scope

This chunk is the final slice of the generated GFX 8.0 graphics-core register mask/shift header. It starts at the last shift macro for `VGT_DEBUG_REG1`, covers the remaining visible VGT debug register fields, VGT/IA/WD performance counter field definitions, DIDT indirect/control/weight/stall/tuning masks, and ends with the file's include-guard close.

The content is data-only C preprocessor material. It contains no structs, enums, functions, inline helpers, or executable statements. The chunk defines 1,647 `#define` lines, almost all in paired `*_MASK` and `*__SHIFT` form.

## APIs And Data Defined

- The public API surface is macro constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `*_MASK` macros identify the bit mask for a field inside a 32-bit register value.
- `*__SHIFT` macros identify the right-shift count needed to extract or encode that field.
- Line 19168 is a cross-chunk continuation: it defines only `VGT_DEBUG_REG1__out_prim_read__SHIFT`; the matching mask is immediately before the requested range.
- Lines 19169-20340 define VGT debug and VGT performance-counter field macros:
  - `VGT_DEBUG_REG2` through `VGT_DEBUG_REG36`, with gaps such as no visible `VGT_DEBUG_REG30` or `VGT_DEBUG_REG35` in this chunk.
  - Hull/domain/tessellation debug state such as HS/LS FIFO busy/full/empty flags, patch and wave counts, GS/ES/VS table and ring-buffer state, GOG/RCM/TM/CM/FRMT state, primitive/index/vertex valid flags, tessellation ring and pipe handshakes, and PA/SPI ready-to-receive signals.
  - `VGT_PERFCOUNTER_SEID_MASK`, `VGT_PERFCOUNTER[0-3]_SELECT`, `VGT_PERFCOUNTER[0-1]_SELECT1`, and `VGT_PERFCOUNTER[0-3]_{LO,HI}`.
- Lines 20403-20480 define IA and WD performance-counter field macros:
  - `IA_PERFCOUNTER0_SELECT` has wider multi-event fields similar to VGT counter 0, while IA counters 1-3 and all WD counters use simpler `PERF_SEL` plus `PERF_MODE` fields.
  - `*_LO` and `*_HI` macros expose full 32-bit low/high counter words with mask `0xffffffff` and shift `0`.
- Lines 20481-20834 define DIDT fields:
  - `DIDT_IND_INDEX` and `DIDT_IND_DATA` full-register fields for indirect DIDT access.
  - Repeated DIDT block families for `SQ`, `DB`, `TD`, `TCP`, and `DBR`: `CTRL0`, `CTRL1`, `CTRL2`, `CTRL_OCP`, and `WEIGHT0_3`/`WEIGHT4_7`/`WEIGHT8_11`.
  - Stall and tuning controls for `SQ`, `TD`, and `TCP`, including stall enable, split stall-delay fields, high-power thresholds, tuning enable, split max-power-delta fields, and added max-stalls-allowed fields on `DIDT_*_CTRL0`.
- Line 20836 closes `#ifndef GFX_8_0_SH_MASK_H`; the matching guard open and earlier register families are outside this chunk.

## Control Flow

There is no runtime control flow in the chunk itself. Control flow is indirect through consumers that include this header and use the macros while programming, reading, or decoding MMIO/config registers.

Typical consuming patterns are:

1. A GFX 8.0 source file includes `gca/gfx_8_0_sh_mask.h` together with generated address definitions from `gca/gfx_8_0_d.h`.
2. Driver code reads a register or prepares a register write.
3. A field value is encoded as `(value << FIELD__SHIFT) & FIELD_MASK`, or decoded as `(reg & FIELD_MASK) >> FIELD__SHIFT`.
4. Power-management or profiling/debug code uses the resulting register values to configure DIDT throttling/power tuning, select performance counter events, or inspect hardware debug state.

The visible chunk therefore affects runtime behavior only through correctness of bit positions. A wrong mask or shift can make downstream code set or inspect the wrong hardware field while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes.
- Its constants describe hardware register layout for GFX 8.0 blocks.
- VGT debug macros are mostly observational: consumers can decode busy, FIFO, ring, table, event, primitive, vertex, tessellation, and handshake state from debug registers.
- VGT/IA/WD performance counter macros affect profiling state by selecting counter events/modes and reading 64-bit counter values split across low/high 32-bit registers.
- DIDT macros affect power-management state. Consumers use them to program dynamic inductive/droop throttling limits, control enable/reset/clock behavior, power bounds, over-current protection power, weights, stall delays, high-power thresholds, tuning controls, and max-stalls-allowed fields.
- Reserved or unused fields such as `SPARE*` and `UNUSED_*` are still part of the published macro surface; consumers may preserve or explicitly write them in table-driven register programming.

## Dependencies

- The sibling address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` provides register addresses such as `ixDIDT_SQ_STALL_CTRL`; this chunk provides field masks and shifts for those registers.
- GFX 8.0 consumers include this header from files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c` directly uses DIDT stall-control macros from this chunk in table-driven PowerTune configuration entries.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c` uses macro names that overlap with the later DIDT stall/max-stall definitions visible here; the exact include path and ASIC target need cross-file confirmation before treating that as a GFX 8.0 consumer.
- Register access depends on AMDGPU/PowerPlay helpers for MMIO/config/indirect register reads and writes. Those helpers are outside this header.
- Closely related generated headers `gfx_7_2_sh_mask.h` and `gfx_8_1_sh_mask.h` contain similar VGT/DIDT macro families; this file must still be treated as the GFX 8.0 contract.

## Risks And Invariants

- Mask and shift values must exactly match the ASIC register specification. These constants are hardware ABI data; small numeric changes can silently misprogram hardware.
- Paired field definitions are an invariant: each field generally needs both a `*_MASK` and a `*__SHIFT`. The requested range intentionally violates this at the start because it begins with only the shift for `VGT_DEBUG_REG1__out_prim_read`.
- Token-pasting and table-driven consumers require exact macro spelling. Renaming a field or changing prefix/suffix structure is a compile-time API break even if the numeric value is unchanged.
- Repeated register families are not interchangeable. VGT, IA, and WD performance counters share shapes but have different field widths for some selectors; blindly copying masks between families can change valid event ranges.
- Repeated DIDT blocks are structurally similar across `SQ`, `DB`, `TD`, `TCP`, and `DBR`, but the chunk only includes stall/tuning/max-stall extensions for `SQ`, `TD`, and `TCP`. A generator or manual edit must not assume every DIDT block has every extension.
- Split fields such as `DIDT_STALL_DELAY_HI/LO`, `MAX_POWER_DELTA_HI/LO`, and `DIDT_MAX_STALLS_ALLOWED_HI/LO` require consumers to compose values consistently across non-contiguous bit ranges.
- Some masks use an `L` suffix while others do not. Formatting or regeneration should preserve literal values and avoid introducing signedness or width surprises in 32-bit build contexts.
- The include guard closes in this chunk. Removing or moving the final `#endif` would affect the whole header, not just the local definitions.

## Unresolved Cross-Chunk References

- The opening license, include guard, and all earlier register-mask families are before this range.
- The matching mask for `VGT_DEBUG_REG1__out_prim_read__SHIFT` is before line 19168.
- Address macros for the registers named here are outside this chunk in `gfx_8_0_d.h`.
- Enumeration values for fields such as performance-counter event selectors, counter modes, DIDT mode values, and tessellation/primitive states are outside this chunk, likely in generated enum headers or hardware documentation.
- The runtime code paths that read VGT debug registers, program performance counters, and apply DIDT/PowerTune tables are outside the requested source range.
- The generator or source database for this generated header is not visible here, so gaps such as missing VGT debug register numbers and block-specific DIDT extensions cannot be justified from this chunk alone.
