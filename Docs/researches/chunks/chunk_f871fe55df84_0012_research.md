# Chunk Research: chunk_f871fe55df84_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 27603-30098

## Scope

This chunk is a middle slice of the generated GC 11.5.0 shift/mask header. It contains C preprocessor constants for bitfield shifts and masks, not register offsets. The matching register addresses live in `gc_11_5_0_offset.h`.

The visible range starts at `SPI_PERFCOUNTER1_SELECT`, after the preceding chunk's `SPI_PERFCOUNTER0_SELECT` block, and ends inside `RLC_PG_DELAY` after `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT`. It is not a standalone complete header slice because the rest of `RLC_PG_DELAY` continues after line 30098.

The chunk covers 343 visible `//` register or address-block markers and 2,145 `#define` lines: 1,073 `__SHIFT` macros and 1,072 `_MASK` macros. The one-count mismatch is caused by the chunk ending before the mask for `RLC_PG_DELAY__POWER_UP_DELAY`.

## APIs And Data Defined

- The API surface is generated macro data in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros provide bit positions and bit masks for 32-bit GC register fields used by AMDGPU register helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`.
- Most masks are `L`-suffixed hexadecimal constants, commonly full-width `0xFFFFFFFFL`, low-bit masks such as `0x000003FFL`, or high-nibble masks such as `0xF0000000L`.
- The range contains no C functions, structs, enums, typedefs, inline helpers, variables, include guards, or executable statements.

Major visible register families include:

- Performance counter selector blocks for SPI, PC, SQ, SQG, SX, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CB, DB, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, and CHA.
- Repeated perfcounter selector layouts with fields such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, `PERF_MODE`, `PERF_MODE1`, `PERF_MODE2`, `PERF_MODE3`, and block-specific `SPM_MODE`.
- SQ/SQG performance and tracing controls: `SQG_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_CTRL`, `SQ_THREAD_TRACE_*`, draw/marker counters, dropped counters, and thread-trace buffer base/size/status fields.
- GCEA, SX, cache, texture, color/depth backend, and shader/cache performance monitor configuration fields.
- RLC streaming performance monitor and accumulator fields: ring base/size/pointers, segment sizing, mux select address/data, accumulator data/control RAM, status, mode, thresholds, pause/status, RSPM request/return, command/ack, and RLC perfmon selectors.
- `addressBlock` sections for `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.
- GRTAVFS/RTAVFS fields for target frequency/voltage, register access control/status, soft reset, PSM, clock control, and GRTAVFS ICG override.
- CP hypervisor and command-processor microcode/cache base fields for PFP, ME, MEC, CPC, MES, and GFX RS64 instruction/data base and bound registers.
- RLC control, status, timers, interrupts, clock counters, microcode control, GPM thread controls, RLCG doorbells, power-gating controls, clock-gating overrides, CGCG/CGLS controls, dynamic WGP power-gating status/request, and the first field of `RLC_PG_DELAY`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor expansion in consumers:

1. AMDGPU code includes the GC 11.5.0 offset header and this shift/mask header.
2. Code reads or prepares a 32-bit register value with helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, or related SOC15 register access macros.
3. Field helpers paste the register and field tokens into macros from this file. For example, a call shaped like `REG_SET_FIELD(v, RLC_PG_CNTL, SMU_HANDSHAKE_DISABLE, 1)` depends on `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE_MASK` and `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE__SHIFT`.
4. The helper clears the masked field, shifts the caller's value by the generated shift, masks it, and combines it into the register word; `REG_GET_FIELD()` performs the inverse mask-and-shift extraction.

The macros therefore steer hardware behavior indirectly. Incorrect field definitions can make otherwise valid driver control flow program the wrong bits for performance monitoring, SQ thread tracing, command-processor cache programming, RLC timers, RLCG doorbells, power gating, or clock gating.

## State And Data Effects

- The chunk has no mutable state and performs no MMIO itself.
- Its constants describe hardware register layout state. Consumers use them to interpret or update 32-bit values read from GC registers.
- Fields in this range affect performance counter event selection, counter modes, sample/accumulator routing, trace buffer configuration, trace status interpretation, CP microcode/cache address programming, RLC control/status reporting, RLC timers and interrupts, clock counters, doorbell data/status, GPM thread enable/priority, power-gating policy, and clock-gating override/control.
- Reserved-field masks are part of the state contract. Read-modify-write code must preserve reserved bits unless the hardware programming sequence explicitly requires otherwise.
- Several fields intentionally cover entire registers, for example `*_DATA_MASK`, timestamp/count fields, doorbell data fields, and WGP status/request masks.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`; it supplies the `reg*`/address constants for the register names whose fields are described here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` directly includes both `gc/gc_11_5_0_offset.h` and `gc/gc_11_5_0_sh_mask.h` for GC 11.5.0 register access.
- Field manipulation depends on AMDGPU helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, plus SOC15 MMIO helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, and `SOC15_REG_OFFSET()`.
- The semantic meaning of performance counter event IDs is external to this chunk. This header gives selector field width and position, but not the event enumeration values placed into `PERF_SEL*`.
- Hardware behavior depends on GC 11.5.0 ASIC documentation or the generator database that produced this file; those sources are not present in this chunk.

## Risks And Invariants

- Exact token spelling is an API invariant. Consumers rely on preprocessor token pasting, so changing names such as `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE_MASK` or `SQ_THREAD_TRACE_CTRL__DRAW_EVENT_EN__SHIFT` breaks builds even if the numeric values are unchanged.
- Shift and mask pairs must stay aligned. A wrong shift with a correct-looking mask, or vice versa, silently extracts or updates the wrong bits.
- The chunk boundary leaves `RLC_PG_DELAY__POWER_UP_DELAY__SHIFT` without its corresponding mask in this range. Local pair-checking must account for the next chunk.
- Repeated perfcounter blocks look mechanically similar but are not all identical. Some selectors expose only one `PERF_SEL`, others expose paired selectors and modes, and SQ selectors use a narrower `0x000001FFL` `PERF_SEL` mask plus `SPM_MODE`.
- Reserved masks should not be treated as writable feature fields. They document occupied bit ranges but usually require preservation across read-modify-write sequences.
- Some generated names are awkward but intentional API names, including lower-case field names like `addr`/`data`, mixed-case `Ultra_Low_Voltage_Enable`, misspelled `CGLS_REP_COMPANSAT_DELAY`, and double `MASK` names such as `RLC_DYN_PG_STATUS__PG_STATUS_WGP_MASK_MASK`.
- Full-width masks can represent payload data, status words, base/bound fragments, or counters. A tooling pass should not assume every `0xFFFFFFFFL` field has the same semantic access mode.
- Address-block comments mark generated grouping only. They do not open C scopes and cannot be used as compile-time namespaces.

## Unresolved Cross-Chunk References

- The preceding chunk contains `SPI_PERFCOUNTER0_SELECT`, which is the first register in the visible SPI perfcounter sequence.
- The following chunk contains the remainder of `RLC_PG_DELAY`, including `POWER_DOWN_DELAY`, `CMD_PROPAGATE_DELAY`, `MEM_SLEEP_DELAY`, and the masks for all visible delay fields.
- The rest of `gc_11_5_0_sh_mask.h` contains additional GC 11.5.0 fields and the final closing preprocessor structure of the header.
- The matching offsets in `gc_11_5_0_offset.h` are needed to resolve actual MMIO register addresses; this chunk only defines field layout inside a register value.
- The driver code that programs most visible RLC, CP, SQ thread-trace, and performance-monitor fields is outside this chunk. This report can identify field contracts but not validate the full hardware programming sequences.
