# Chunk Research: chunk_99c66eb8a16a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`
Line range: 1-2941

## Scope

This chunk is the first 2,941 lines of the generated AMD GC 9.0 register-default header. It starts with the AMD MIT-style license, opens the `_gc_9_0_DEFAULT_HEADER` include guard, and defines default reset/programming values for many Graphics Core register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, variables, inline helpers, or executable statements. The public surface is a large set of `#define` constants named mostly `mm<REGISTER>_DEFAULT`, with one include-guard macro. In this range there are 2,827 `#define` lines; 2,826 are `mm*` register-default constants and 376 register defaults are non-zero.

## APIs And Data Defined

The macro API maps GC 9.0 register names to 32-bit default values. Consumers include the matching offset and shift/mask headers to turn the same symbolic register names into MMIO accesses, then use these defaults as initial values or restoration values before setting selected fields.

Visible address blocks and ranges:

- Lines 25-69, `gc_grbmdec`: GRBM control/status, reset, traps, scratch, RSMU, IH credit, UTCL2 invalidation range, and error defaults.
- Lines 70-144, `gc_cpdec`: CP/CPC/CPF status, stalls, free counts, ME/MEC controls, ring read pointers, queue thresholds, ROQ/STQ/MEQ state, and interrupt debug defaults.
- Lines 145-207, `gc_padec`: VGT/WD/IA/PA setup defaults for primitive assembly, DMA FIFOs, cache invalidation, shader-array config, UTCL1 controls, binning event controls, and scan-converter controls.
- Lines 208-346, `gc_sqdec`: SQ/SQC/LDS/shader memory defaults, interrupt mask/message controls, UTCL1 controls, shader trap base/memory addresses, SQC EDC, VM controls, and SPI/SX/TMP wave-related setup.
- Lines 347-429, `gc_shsdec`: shader/SPI/SX per-shader-stage controls, LDS/SQ watch/debug defaults, wave-limit registers, and trap-screen bounds.
- Lines 430-442, `gc_tpdec`: texture block defaults for TD, TA, TCP config, and scratch.
- Lines 443-458, `gc_gdsdec`: GDS/GWS/OA/append/consume and GDS CSB defaults.
- Lines 459-546, `gc_rbdec`: DB/CB/RB backend, compression, DCC, debug, Coher, SX/CB/DB controls, and backend-disable defaults.
- Lines 547-577, `gc_rmi_rmidec`: RMI controls, queues, cache counter, credits, debug, and spare defaults.
- Lines 578-591, `gc_utcl2_atcl2dec`: ATC L2 control, fault-status, debug, perf control, address-translation, and clock-gating defaults.
- Lines 592-622, `gc_utcl2_vml2pfdec`: VM L2 controls, protection-fault status/default address, fault counters, context invalidation response, and clock-gating defaults.
- Lines 623-828, `gc_utcl2_vml2vcdec`: VM context 0-15 controls, page-table bases/starts/ends, invalidate requests, PASID mappings, and invalidation acknowledgement defaults.
- Lines 829-861, `gc_utcl2_vmsharedpfdec` and `gc_utcl2_vmsharedvcdec`: VM aperture, AGP/FB locations, local HBM lock, and L1 TLB defaults.
- Lines 862-905, `gc_tcdec`: TCP/TCC/TCA/TCI invalidation, EDC, debug, and TCC control defaults.
- Lines 906-1154, `gc_shdec`: shader program resources, user data, scratch, dispatch, compute queue/thread-trace, persistent-state, and compute debug defaults.
- Lines 1155-1468, `gc_cppdec`, `gc_cppdec2`, and `gc_cpphqddec`: CP queue, MQD/HQD, IB, doorbell, EOP, semaphore, VMID, interrupt, dequeue, and context-save defaults.
- Lines 1469-1499, `gc_didtdec` and `gc_gccacdec`: DIDT indirect access and graphics CAC/temperature/current accumulator defaults.
- Lines 1500-1644, `gc_tcpdec`, `gc_gdspdec`, and `gc_rasdec`: TCP watch/perf controls, GDS VMID/GWS/OA state, GDS perf and context-switch counters, and RAS signature defaults.
- Lines 1676-2579, `gc_gfxdec0` and `gc_gfxudec`: the largest visible register groups, covering DB/CB color/depth state, PA/VGT/SPI/SX shader and raster state, CP EOP/dma/debug controls, and user-facing graphics pipeline defaults.
- Lines 2580-2787, `gc_perfddec`, `gc_utcl2_atcl2pfcntrdec`, and `gc_utcl2_vml2prdec`: low/high perf-counter value defaults for CP, GRBM, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB/DB/RLC/RMI and UTCL2 counters.
- Lines 2788-2941, start of `gc_perfsdec`: perf-counter selector and control defaults for CP, GRBM, WD/IA/VGT/PA/SPI/SQ/SX/GDS/TA/TD/TCP/TCC/TCA/CB/DB and the beginning of RLC SPM perfmon setup.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard opened at line 20; its closing `#endif` is outside this range.

At runtime these constants influence driver control flow indirectly:

1. A GC 9.0 consumer includes `gc_9_0_default.h` together with `gc_9_0_offset.h` and `gc_9_0_sh_mask.h`.
2. The consumer reads or seeds a 32-bit register value, often with an `mm*_DEFAULT` macro.
3. It updates named fields via `REG_SET_FIELD`/`WREG32_FIELD15` or writes the value through `WREG32_SOC15`, `WREG32_SOC15_RLC`, `amdgpu_ring_emit_wreg`, or related AMDGPU MMIO/ring helpers.
4. The hardware interprets the resulting register value as queue, VM, cache, shader, raster, RAS, or perf-monitor state.

Visible examples outside this header include `gfxhub_v1_0.c`, where `mmVM_L2_CNTL3_DEFAULT` and `mmVM_L2_CNTL4_DEFAULT` seed VM L2 cache programming before selected fields are overwritten, and `gfx_v9_0.c`, where `mmSPI_WCL_PIPE_PERCENT_CS0_DEFAULT` and `mmSPI_WCL_PIPE_PERCENT_GFX_DEFAULT` restore wave-limit registers when QoS limiting is disabled.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data representing GC 9.0 register reset/default values.

State affected by consumers includes:

- GRBM global graphics control, reset, trap, clock, scratch, and error state.
- Command processor, MEC/CPC/CPF, HQD/MQD, ring, doorbell, IB, EOP, VMID, and queue scheduling state.
- GFX pipeline defaults for VGT/PA/SPI/SQ/SX/DB/CB/RB/TC/GDS and compute dispatch registers.
- VM/GFXHUB translation state, including VM context page-table defaults, invalidation, fault reporting, system aperture, FB/AGP locations, and L1/L2 TLB/cache controls.
- Shader memory, scratch, trap, user-data, wave-limit, and thread-trace defaults.
- RAS signature controls and EDC-related defaults for selected cache/texture blocks.
- Performance counter, selector, window, sample-delay, and RLC SPM defaults.

Many defaults are zero, indicating reset/inactive state for status, counters, addresses, queue pointers, debug controls, and perf counters. Non-zero defaults encode hardware reset policy or driver baseline values such as queue thresholds, FIFO depths, interrupt masks, VM/cache controls, binning controls, perf-counter selector masks, and wave-limit restore values.

## Dependencies

- Direct include users visible in this repository are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- `vega10_inc.h` aggregates this header with `gc_9_0_offset.h` and `gc_9_0_sh_mask.h`, plus other Vega10 THM/MP/NBIO generated register headers.
- Correct use depends on the matching GC 9.0 offset header for `mm<REGISTER>` offsets and the matching shift/mask header for fields such as `VM_L2_CNTL3`, `VM_L2_CNTL4`, and SPI wave-limit registers.
- Register access depends on AMDGPU SOC15 helper macros and functions such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_RLC`, `WREG32_FIELD15`, `REG_SET_FIELD`, and ring write helpers.
- The authoritative semantics for each bit field are not in this default header; they are split across generated shift/mask headers, hardware documentation, and consuming driver code.

## Risks And Invariants

- The primary invariant is exact register-map fidelity. A wrong default can silently program hardware into a bad baseline, causing VM faults, queue failures, hangs, rendering corruption, broken QoS restore, or misleading performance/RAS state.
- Macro names are part of the API. Consumers refer to exact generated names, often through register/field helper macros, so renaming or changing prefixes/suffixes is a build-breaking change even if values are unchanged.
- Default values are generation-specific. GC 9.0 defaults must not be mixed with adjacent GC generations or with offset/shift headers from a different ASIC version.
- Zero defaults are meaningful. Bulk cleanup that removes apparently redundant zero definitions would break token-pasting consumers and compile-time references.
- Non-zero defaults often encode masks or reset-safe selector values rather than obvious booleans. Examples in this chunk include CP queue thresholds, VM L2 controls, SPI/SQ/TCP/TCC/TCA perf selector defaults, and `mmSQ_PERFCOUNTER_MASK_DEFAULT`.
- Several blocks contain repeated instance/context families, especially VM contexts 0-15, CP queues/HQDs, shader stages, perf counters, and color/depth targets. Copy/paste or generation errors may compile cleanly while targeting the wrong hardware instance.
- Some defaults are used as seeds before field modification. A change to an unrelated preserved bit in a default can affect a later register write even when the consuming code only appears to set one or two fields.
- The chunk is not a standalone complete header because the include guard and `gc_perfsdec` block continue past line 2941.

## Unresolved Cross-Chunk References

- `gc_perfsdec` continues after line 2941 with the rest of the RLC SPM sample-delay, mux/select, RLC perf counter, and later performance-control defaults. Analysis of performance selector coverage is incomplete without the next chunk.
- The closing include guard and later address blocks are outside this range, including `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, `gc_rlcpdec`, `gc_pwrdec`, `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, `gc_hypdec`, and indirect blocks such as `gccacind`, `secacind`, `sqind`, and `didtind`.
- Field-level interpretation requires `gc_9_0_sh_mask.h`; this chunk only gives whole-register defaults.
- Absolute MMIO addresses require `gc_9_0_offset.h` and SOC15 base-address data; this chunk does not define register offsets.
- The generated source database/tool that produced these defaults is not present in this chunk, so hardware reasons for specific reset values, gaps, aliases, and repeated instance patterns remain external.
