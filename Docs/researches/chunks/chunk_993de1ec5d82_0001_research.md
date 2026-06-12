# Chunk Research: chunk_993de1ec5d82_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 1-2548

## Scope

This chunk is the opening portion of a generated AMD GPU GC 11.5.0 register-offset header. It starts with the AMD/MIT-style license and the `_gc_11_5_0_OFFSET_HEADER` include guard, then exports preprocessor constants for hardware register offsets and companion base-index constants.

The chunk contains 1,194 register offset macros and 1,194 matching `_BASE_IDX` macros in the requested range, plus the include-guard macro. There are no functions, structs, enums, inline helpers, or executable statements.

## API Surface

The public API in this chunk is entirely macro based:

- `reg...` macros define register offsets as hexadecimal constants.
- `reg..._BASE_IDX` macros define which register base array/index should be used with the offset. Most early GC/MMIO blocks use base index `0`; several perf/hypervisor/power decode blocks use base index `1`.
- Address-block comments group macros by generated hardware block and provide the corresponding hardware base address comment, but the comments are not consumed by C code.

Major address blocks visible in this chunk:

- `gc_sdma0_sdma0dec`, base `0x4980`: SDMA0 public decode registers, including global SDMA control/status, UTCL1 status/invalidation, timestamps, error logging, and queue register windows for queues 0-7.
- `gc_sdma0_sdma0hypdec`, base `0x3e200`: SDMA0 hypervisor/virtualization-facing registers such as microcode address/data, VM context, active function id, reset request, and VM/F32 controls.
- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma0perfddec`: SDMA0 performance counter select/config and data result registers.
- `gc_sdma0_sdma0pwrdec`: SDMA0 clock/power-control register `regGFX_ICG_SDMA0_CTRL`.
- `gc_grbmdec`: GRBM control, status, trap, reset, error, UTCL2 invalidation range, fence range, and scratch registers.
- `gc_cpdec`: command processor debug/status/stall/busy counters, instruction pointers, ring read/write pointer support, command index/data, queue/stat threshold registers, and debug registers.
- `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`: graphics pipeline, shader, texture, GDS, DB/CB/RB/GB configuration and diagnostic registers.
- `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3`: GCEA DRAM/IO priority, arbitration, credit, latency, and miscellaneous registers.
- `gc_spipdec2`, `gc_rmi_rmidec`, `gc_dbgu_gfx_dbgu_gfx_ports_a_blk`, `gc_pmmdec`, and `gc_utcl1dec`: SPI pipe control, RMI debug/performance, debug-port, PMM, and UTCL1 registers.
- `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`, `gc_gcvmsharedvcdec`, and `gc_gcvml2vcdec`: GC VM shared apertures, VM L2 controls/status/fault reporting, ATC L2 controls, L2 TLB translation-assist registers, VM context controls, invalidate-engine sem/req/ack/range registers, per-context page-table base/end registers, and PTE-cache fragment-size registers.
- `gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_gcatcl2perfddec`, `gc_gcatcl2pfcntrdec`, `gc_gcl2tlbprdec`, `gc_gcvml2perfsdec`, and the beginning of `gc_gcvml2pldec`: GCVM/ATC/L2TLB performance counter result/select/config registers.

The register macro naming is the contract used by other AMDGPU source files. Consumers are expected to combine these offset macros with the corresponding `_BASE_IDX` macro through AMDGPU register access helpers/macros defined elsewhere.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the header guard:

- `#ifndef _gc_11_5_0_OFFSET_HEADER`
- `#define _gc_11_5_0_OFFSET_HEADER`

The matching `#endif` is outside this chunk because the full header continues well beyond line 2548.

## State and Data Model

This chunk does not allocate or mutate state. It describes hardware-visible register locations as compile-time constants. The apparent state belongs to the GPU hardware blocks represented by the register names:

- SDMA queues expose ring-buffer state (`RB_BASE`, `RB_RPTR`, `RB_WPTR`, poll addresses), indirect-buffer state (`IB_*`), doorbell state, preemption controls, context status, scheduling controls, and mid-command save/restore data.
- GRBM/CP/GFX pipeline blocks expose busy, stalled, trap, reset, scratch, cache, arbitration, and debug state.
- VM blocks expose aperture limits, page-table base/end registers, invalidation engines, fault status/address/default-address registers, context controls, and per-context PTE-cache settings.
- Performance-counter blocks expose counter select/config/result registers, mostly using base index `1`.

All offsets are encoded as C integer macro literals. The chunk relies on the generated one-register/one-base-index pairing being exact; there is no type system enforcement.

## Dependencies

Direct dependencies in this chunk are minimal:

- C preprocessor support for include guards and macro expansion.
- The broader AMDGPU register-access convention, where register offsets and `_BASE_IDX` values are passed to MMIO access helpers.
- Companion headers outside this chunk that define bit fields, masks, shifts, or higher-level access helpers for these register names.
- Hardware documentation/generator data for GC 11.5.0 register maps; this file is generated data rather than hand-authored logic.

The chunk introduces symbols that may be consumed by many driver modules but does not include other headers itself.

## Risks

- Offset or base-index mistakes have high impact: consumers may read or write the wrong MMIO register, potentially affecting GPU initialization, scheduling, VM invalidation, fault handling, performance counters, or reset paths.
- The repeated SDMA queue register pattern is mechanically regular but vulnerable to copy/generation errors. Queue register windows advance in fixed-looking strides, so one wrong value may be hard to spot in review.
- Several functional areas expose low-level control or fault registers (`SOFT_RESET`, `TRAP_*`, `VM_*`, `INVALIDATE_*`, `PROTECTION_FAULT_*`). Incorrect use by consumers can cause hangs, missed fault reporting, or stale translations.
- `regSDMA0_GPU_IOV_VIOLATION_LOG_BASE_IDX` appears without a visible offset macro in this chunk, unlike the normal offset/base-index pairs. This may be intentional if the offset macro is generated elsewhere or omitted, but it is a local irregularity worth preserving in merged research.
- The header guard opens in this chunk and closes later. An isolated parser or partial include of only this chunk would be syntactically incomplete.
- The chunk ends at line 2548 in the middle of the `gc_gcvml2pldec` performance-counter configuration block, after `regGCUTCL2_PERFCOUNTER3_CFG_BASE_IDX`; later related counter config macros are outside this report.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_gc_11_5_0_OFFSET_HEADER` is outside this chunk.
- Remaining `gc_gcvml2pldec` registers continue after line 2548, so the complete GCUTCL2/GCMC VM L2 performance-counter config set must be resolved in a later chunk.
- Bitfield definitions for these registers are likely in corresponding `*_sh_mask.h` headers and are not visible here.
- Call sites that use these macros through AMDGPU register access helpers are outside this file and should be correlated separately for semantic behavior.
- Later chunks may contain additional GC 11.5.0 register blocks using the same naming and base-index conventions; merged research should avoid treating this first chunk as the complete file.
