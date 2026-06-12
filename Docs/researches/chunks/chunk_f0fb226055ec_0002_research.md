# Chunk Research: chunk_f0fb226055ec_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 2580-5027

## Scope

This chunk is a middle slice of the generated AMD GC 11.5.0 shift/mask header. It defines preprocessor constants for register bit positions and bit masks. The range starts in the tail of `SDMA0_F32_CNTL`, then covers SDMA0 performance registers, GRBM, CP, PA/GE/VGT/WD/IA, SQ/SQC/LDS/SP, SX/SPI, TD/TA, GDS, and ends in the middle of `DB_DEBUG`.

The content is data-only. It contains 2,173 `#define` lines: 1,092 `__SHIFT` macros and 1,081 `_MASK` macros across 244 visible register macro families. There are no functions, structs, enums, conditionals, loops, or runtime statements.

## APIs And Data Defined

The exported API surface is the set of register-field macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants with matching register offsets and AMDGPU register helper macros to pack, extract, poll, or decode hardware register fields.

Visible address blocks and main register families are:

- Boundary carry-in from `gc_sdma0_sdma0hypdec`: the remaining `SDMA0_F32_CNTL` thread control masks for F32 halt, reset, enable, checksum-clear, and thread priorities.
- `gc_sdma0_sdma0perfsdec`: SDMA0 performance-counter select/config/control registers, including counter 0/1 config, range select, mode, enable, clear, and global result control.
- `gc_sdma0_sdma0perfddec`: SDMA0 performance-counter low/high result fields and compare-value fields.
- `gc_sdma0_sdma0pwrdec`: `GFX_ICG_SDMA0_CTRL` clock soft-override bits for SDMA0 F32, performance counter, CE, dynamic, and register clocks.
- `gc_grbmdec`: GRBM control, status, power, read/write error, trap, interrupt, scratch, fence, invalid-pipe, UTCL2 invalidation range, and async VF violation fields.
- `gc_cpdec`: command processor debug/status/busy/stall fields for CPC, CPF, PFP, ME, MEC, CSF, queues, ROQ/STQ/MEQ thresholds and pointers, ring-buffer read/write pointers, command index/data, free counts, instruction pointers, and private-instruction/private-register interrupt debug bits.
- `gc_padec`: PA, GE, VGT, WD, IA, and graphics-pipe control/status fields for draw/DMA FIFO depths, UTCL1 control/status, QoS, shader-array/unit disable, rate controls, safe-register state, and primitive/geometry status.
- `gc_sqdec`: SQ/SQC/LDS/SP/SQG shader control and status fields, including mode/config flags, FIFO sizes, arbitration, host trap status, GL1H status, shader-rate config, interrupt message/mask fields, watchpoint address/control registers, indirect index/data, command fields, and miscellaneous SQC configuration.
- `gc_shsdec`: SX/SPI shader interface fields for debug, max wave IDs, graphics/CSG pipe control, EDC counts, PS CU enable, wavefront lifetime limits/status, load-balancer controls/data, WGP masks, export and scoreboard buffer sizes, active wave counts, trap-screen registers for pipes 0/1, and SPI crawler configuration.
- `gc_tpdec`: TD/TA texture pipe control, status, power, scratch, LOD/derivative/filter/cache/debug controls, and TA status counters.
- `gc_gdsdec`: GDS configuration, busy/status, enhancement, protection fault and VM protection fault decode fields, plus EDC counters for GDS, GRBM, OA, PHY, and pipe errors.
- Boundary carry-out into `gc_rbdec`: the first part of `DB_DEBUG`, with depth/stencil compression, fetch, HiZ/HiS, fast-Z/stencil, cull, viewport, z-plane, and cache/sync debug controls. Its masks continue after this chunk.

## Control Flow

There is no local runtime control flow. The only ordering is generated textual grouping by `// addressBlock:` comments and register-name comments.

The indirect consuming flow is:

1. GC 11.5.0 driver code includes `gc_11_5_0_offset.h` and this `gc_11_5_0_sh_mask.h` header.
2. Code reads or prepares a 32-bit register value using the matching `reg*` offset macro.
3. Field values are shifted by `__SHIFT` constants and masked with `_MASK` constants, usually through AMDGPU/SOC15 field helper macros or explicit bit operations.
4. The resulting value is written to hardware, or readback/status/error values are decoded and polled.

One direct include of this header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`. Many macros in this chunk are also part of the shared generated GC register ABI used by other ASIC-generation code patterns.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its macros are compile-time constants.

State affected by consumers includes:

- SDMA0 micro-engine and performance-monitor programming through F32 control, perf counter select/config, and result registers.
- GRBM global graphics state through idle/busy polling, power/clock controls, soft reset controls, traps, read/write error reporting, fences, scratch registers, and UTCL2 invalidation ranges.
- CP queue and pipeline diagnostics through CPC/CPF/PFP/ME/MEC status, busy, stall, ring, ROQ/STQ/MEQ, command, and instruction-pointer fields.
- Primitive assembly and geometry path state through PA/GE/VGT/WD/IA control/status and safe-register fields.
- Shader core behavior and diagnostics through SQ/SQC/LDS/SP/SQG/SPI/SX configuration, watchpoints, interrupts, trap screens, wave lifetime, active wave counts, load-balancer, and crawler fields.
- Texture pipe behavior and diagnostics through TD/TA control, power, status, scratch, and cache/filter/debug fields.
- GDS and ordered-append/error state through busy/status fields, protection-fault decode fields, VMID/address fault fields, and EDC counters.
- Depth-buffer debug behavior through the visible `DB_DEBUG` fields at the end of the chunk.

## Dependencies

- Matching register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`.
- Default/reset values, where generated for this ASIC generation, are expected in the matching `gc_11_5_0_default.h` header family if present.
- Field packing and extraction depend on AMDGPU register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32`, and `WREG32` in the wider driver.
- Hardware meaning depends on the GC 11.5.0 register database that generated this file; this header records bit locations but not behavioral prose, access permissions, reset semantics, or write-one-to-clear rules.
- The direct include user found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c`; use of individual macros may be indirect through common helper patterns, token-pasting, or code shared with adjacent GC versions.

## Risks And Invariants

- Numeric shifts and masks are an ASIC contract. A one-bit drift can silently program or decode the wrong hardware field while still compiling.
- Macro names are API tokens. Register name, field name, double-underscore placement, and `_MASK`/`__SHIFT` suffixes must remain exact for direct references and token-pasting helpers.
- Shift/mask pairs must remain consistent: each mask should cover the bit range implied by its shift and field width. Manual edits risk creating mismatched pairs.
- Reserved and `UNUSED` fields appear throughout the chunk, especially in status, control, and fault registers. Consumers should preserve reserved bits according to hardware rules rather than assuming they are safe scratch bits.
- Several register families are repeated by index, instance, pipe, WGP, queue, or watchpoint, such as performance counter 0/1, scratch registers 0-7, SQ watch 0-3, SPI lifetime and active-count registers, and trap-screen pipe 0/1. Off-by-one edits can compile while targeting the wrong lane or queue.
- Busy/status/error/fault masks are often used in polling and diagnostics. Incorrect masks can cause false idle detection, missed fault reports, or misleading debug output.
- Some fields cover full 32-bit values, such as counter low/high, data, scratch, and pointer fields. Treating all macros as narrow bit flags would be wrong.
- `CP_INT_STAT_DEBUG` appears in this range without a preceding `//CP_INT_STAT_DEBUG` register comment, unlike most register families. Tools that derive inventory only from comment markers could miss those four macros.
- This chunk starts and ends on arbitrary line boundaries. Local completeness checks must account for partial `SDMA0_F32_CNTL` and `DB_DEBUG` definitions.

## Unresolved Cross-Chunk References

- `SDMA0_F32_CNTL` begins before line 2580. This chunk only contains the later shift and mask definitions for that register; the register comment and first field definition are in the previous chunk.
- `DB_DEBUG` continues after line 5027 with additional masks and following DB debug registers. This chunk contains all visible shifts for `DB_DEBUG` and only the first part of its masks.
- The header prologue, include guard, license, earlier SDMA0 queue and hypervisor register fields, and later RB/DB fields are outside this chunk.
- Address interpretation requires the matching offset header; this chunk does not provide MMIO addresses, base indices, register access types, or instance routing.
- Behavioral interpretation requires hardware documentation or consuming driver code. The names expose likely roles for status, busy, reset, fault, and debug fields, but exact side effects and access sequencing are not defined here.
