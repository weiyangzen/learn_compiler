# Chunk Research: chunk_56d719d58ca5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 1-2516

## Scope

This chunk is the opening slice of the generated AMD GC 9.1 register-offset header. It contains the AMD MIT-style license, opens the `_gc_9_1_OFFSET_HEADER` include guard, and defines memory-mapped graphics-core register offset macros plus matching `*_BASE_IDX` selector macros.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It covers early-to-mid GC address blocks from `gc_grbmdec` through the start of `gc_shdec`, including GRBM, CP, PA/VGT/WD, SQ/SQC, shader/SPI front-end controls, texture/GDS/RB blocks, GCEA/RMI/debug ports, UTCL2/VM address translation blocks, TC/TCP/TCC/TCA cache blocks, pixel/vertex/geometry/local shader register windows, common shader user data, and the beginning of compute dispatch registers. The chunk ends at the paired macro for `mmCOMPUTE_STATIC_THREAD_MGMT_SE3`; additional compute registers continue on line 2517 and later.

## APIs And Data Defined

- The exported API is a large set of preprocessor constants named `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants are register offsets within the GC register map. Examples in this chunk include `mmGRBM_CNTL 0x0000`, `mmCP_ME_CNTL 0x01b6`, `mmGB_ADDR_CONFIG 0x063e`, `mmVM_CONTEXT0_CNTL 0x0880`, `mmSPI_SHADER_PGM_RSRC3_PS 0x0c07`, and `mmCOMPUTE_DISPATCH_INITIATOR 0x0e00`.
- `mm<REGISTER>_BASE_IDX` constants provide the generated base-address segment selector consumed by SOC15 register-address macros. Every visible register offset macro in this range has a visible companion `*_BASE_IDX`, and all visible base-index values are `0`.
- The chunk contains 2,419 `#define` lines: one include-guard define, 1,209 register-offset macros, and 1,209 matching base-index macros.
- Address-block comments partition the constants by hardware decoder region. Visible blocks and base comments include `gc_grbmdec` at `0x8000`, `gc_cpdec` at `0x8200`, `gc_padec` at `0x8800`, `gc_sqdec` at `0x8c00`, `gc_shsdec` at `0x9000`, `gc_tpdec` at `0x9400`, `gc_gdsdec` at `0x9700`, `gc_rbdec` at `0x9800`, `gc_ea_gceadec2` at `0x9c00`, `gc_rmi_rmidec` at `0x9e00`, `gc_dbgu_gfx_dbgudec` at `0x9f00`, UTCL2/VM blocks from `0xa000` through `0xa600`, `gc_ea_gceadec` at `0xa800`, `gc_tcdec` at `0xac00`, and `gc_shdec` at `0xb000`.

Major visible register families include:

- GRBM global graphics management: control, status, per-SE status, soft reset, clock gating, traps, scratch registers, IOV/RSMU errors, UTCL2 invalidation ranges, and chip revision.
- CP command processor and MEC/CPC/CPF state: status/busy/stall registers, instruction pointers, ring read pointers, queue thresholds, ROQ/STQ/MEQ availability, command index/data, and CE queue statistics.
- PA/VGT/WD geometry pipeline registers: vertex/vector eject, DMA FIFO depths and controls, primitive config, shader-array config, UTCL1 controls/status, binner event/perf controls, trap-screen locks, and scan-converter enhancements.
- SQ/SQC shader core registers: runtime/config controls, shader trap base/memory addresses, indirect access registers, timestamps, instruction-category decode aliases at shared offsets, EDC counters, thread-trace words, resource descriptor words, scratch words, and instruction/data cache UTCL1 controls/status.
- SPI/SX shader interpolation and wavefront control: shader front-end controls, pixel shader CU enable, wave lifetime limits/status, live wave counters, trap screen registers, GDS credits, and export/scoreboard sizing.
- Texture, GDS, render backend, and cache blocks: TD/TA controls/status, GDS fault/EDC/DSM registers, DB/CB/GB tiling and backend registers, TC/TCP/TCC/TCA cache controls, policies, EDC counters, writeback/invalidate, and soft reset.
- VM/UTCL2 and memory-aperture configuration: ATC L2 controls/status, VM L2 protection/fault/default addresses, VM contexts 0-15, invalidate engine sem/request/ack/address ranges for engines 0-17, page-table base/start/end registers, MC VM aperture/framebuffer/AGP/HBM registers, and TLB controls.
- Shader stage and compute programming registers: PS/VS/ES/GS/HS/LS program address/resource registers, 32 user-data registers for several stages, common shader user-data registers, and initial compute dispatch dimensions, program address, resource, VMID, resource limits, and static thread-management registers.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants used by other driver code to calculate MMIO addresses.

The typical consuming flow is:

1. GC 9.1 driver code includes this offset header and, when field access is needed, the matching `gc_9_1_sh_mask.h` header.
2. SOC15 helper macros receive a symbolic register name such as `mmCP_ME_CNTL` or `mmGB_ADDR_CONFIG`.
3. Token-pasting/register-address helpers combine the IP block, instance, `mm<REGISTER>`, and `mm<REGISTER>_BASE_IDX` values to derive the final MMIO address.
4. Runtime code then calls read/write/update helpers or golden-register programming helpers against that computed address.

This chunk therefore affects runtime control only indirectly. Any wrong offset or base index can cause later initialization, reset, command submission, VM invalidation, shader setup, cache programming, or power/debug code to read or write a different hardware register than intended.

## State And Data Effects

- The chunk has no mutable C state and performs no direct reads or writes.
- Its constants describe hardware register state that consumers may read or mutate through MMIO.
- Visible state domains include global graphics reset/status, command processor rings and queues, geometry and primitive pipeline controls, shader program/user-data state, wavefront/debug/thread-trace state, texture/cache coherency controls, render backend tiling/backend configuration, VM context and invalidation state, memory aperture ranges, error/EDC counters, and compute dispatch state.
- Offset aliases are intentional in several places and represent hardware decode views rather than independent storage. Examples visible in this range include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both at `0x01c0`, many SQ instruction-category aliases at `0x037f`, multiple SQ thread-trace word formats at `0x03b0`/`0x03b1`, and WREXEC/thread-trace second-word aliases at `0x03b1`.
- All base indices in the visible range are `0`, so this chunk assumes the relevant GC 9.1 registers are addressed through the first generated base segment for these decoder blocks.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c` directly includes `gc/gc_9_1_offset.h`; in the inspected opening of that file the include sits beside MP and SDMA offset headers used by SOC15 register access.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` contains GC 9.1 golden-setting tables and runtime register programming that use many `mm...` names defined by GC offset headers, including several visible in this chunk such as CB/DB/GB/IA/PA/RMI/TA/TCP/TD/VGT/WD registers.
- The matching field definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`, which supplies masks and shifts for fields in many registers whose offsets are defined here.
- Register access depends on AMDGPU/SOC15 helpers such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_RLC`, and `soc15_program_register_sequence`.
- Neighbor generated GC headers such as `gc_9_0_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_1_offset.h`, and later GC 10/11/12 offset headers provide related but ASIC-specific register maps. Names can match across ASIC generations while numeric offsets differ, so consumers must include the correct header for the selected IP version.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-value change can silently redirect MMIO to an unrelated graphics-core register.
- Each visible offset macro should keep its exact companion `*_BASE_IDX` macro. Token-pasting users rely on the naming convention, not just the numeric values.
- Shared numeric offsets must not be treated as duplicate-definition bugs without hardware context. SQ instruction decode aliases, thread-trace word format aliases, and command processor ring aliases are visible intentional overlaps.
- The generated block comments are important context for reviewers and regeneration checks, but the compiler sees only macros. Moving a macro to the wrong block may not break compilation while still making manual auditing harder.
- All visible `*_BASE_IDX` values are `0`; introducing a nonzero base index would change absolute address calculation and should be validated against the generated ASIC register database.
- Many visible registers are low-level reset, VM, cache, trap, and shader dispatch controls. Incorrect downstream writes can hang command submission, corrupt VM invalidation, break firmware handoff, or produce hard-to-debug GPU faults.
- This chunk opens the include guard but does not close it. The requested range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `gc_9_1_offset.h` after line 2516 continues the `gc_shdec` block, starting with `mmCOMPUTE_RESTART_X` on line 2517, and later contains additional compute, CP ring, RLC, SDMA-facing, and other GC register offsets plus the closing `#endif`.
- Field-level meanings are outside this chunk and require `gc_9_1_sh_mask.h` or the hardware register specification.
- Absolute MMIO addresses cannot be resolved from this chunk alone because the generated SOC15 base-address tables and helper macro expansions are outside the file.
- Some dependencies visible through consumer code reference macros that are outside this requested line range, such as `mmCP_RB0_RPTR_ADDR`, `mmCP_RB0_RPTR_ADDR_HI`, `mmCP_MEC1_F32_INT_DIS`, `mmCP_MEC2_F32_INT_DIS`, and later RLC/CP registers.
- The authoritative generator or source register database is not present in this chunk, so the reason for register gaps, aliases, and block ordering must be verified externally during any regeneration or manual edit.
