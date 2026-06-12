# Chunk Research: chunk_56c5f36dbf47_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`  
Line range: 1-2944

## Scope and Purpose

This chunk is the first 2944 lines of the generated AMDGPU GC 10.1.0 default-register header. It provides preprocessor constants whose names follow the register macro convention `mm<REGISTER>_DEFAULT` and whose values are the default 32-bit reset/init values for Navi10-era graphics core registers.

There are no C functions, structs, enums, variables, or executable statements in this range. The file begins with AMD's permissive license and the `_gc_10_1_0_DEFAULT_HEADER` include guard, then lists default values grouped by generated `// addressBlock:` comments. The requested range ends inside the `gc_gfxdec0` block after viewport/scissor default macros; the full block and include guard continue in later lines.

## APIs

The public surface is entirely macro-based. Each macro expands to a literal hexadecimal integer suitable for use as a reset/default value when driver code initializes or masks a corresponding hardware register.

Visible address blocks and macro counts in this chunk:

- `gc_sdma0_sdma0dec`, lines 25-522: SDMA0 defaults for power, clocks, status, UTCL1, EDC, performance counters, interrupt/IOV logs, and GFX/PAGE/RLC0-RLC7 ring, IB, doorbell, preemption, AQL, and mid-command registers.
- `gc_sdma1_sdma1dec`, lines 523-1016: SDMA1 defaults mirroring SDMA0's public queue families and engine control state, with SDMA1-specific status/default identifiers.
- `gc_grbmdec`, lines 1017-1062: GRBM control/status, soft reset, clocks, traps, scratch registers, read/write/IOV errors, fence ranges, and UTCL2 invalidation range defaults.
- `gc_cpdec`, lines 1063-1137: command processor status, busy/stall counters, ME/MEC controls, ring read/write pointer defaults, queue thresholds, ROQ/STQ/MEQ availability, and header/instruction pointer dumps.
- `gc_padec`, lines 1138-1214: primitive assembly, geometry, VGT, WD/IA UTCL1, PA/SC binner, shader-array config, cache invalidation, and raster/frontend FIFO defaults.
- `gc_sqdec`, lines 1215-1291: shader queue/SQC/LDS config, thread trace, watchpoints, UTCL0 controls, interrupt masks, timing, EDC, and indirect-index defaults.
- `gc_shsdec`, lines 1292-1368: shader processor interface and SX defaults, including wave limits, lifetime controls/statuses, export/scoreboard buffer sizing, WGP masks, GDS credits, and trap-screen base/mask registers.
- `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, and small memory/client blocks, lines 1369-1611: texture/TA/TD controls, GDS controls/faults/EDC, DB/CB/GB backend and tile/macro-tile defaults, GCEA, RMI, PMM, UTCL1, and GC ATC L2 defaults.
- `gc_gcvml2pfdec`, `gc_gcvml2vcdec`, `gc_gcvmsharedpfdec`, and `gc_gcvmsharedvcdec`, lines 1612-1889: GCVM L2 protection-fault, VM context, invalidate-engine semaphore/request/ack/address-range, page-table base/start/end, shared virtualization, aperture, FB/AGP, and MX L1 TLB defaults.
- `gc_gceadec`, `gc_tcdec`, `gc_shdec`, `gc_cppdec`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, `gc_tcpdec`, `gc_gdspdec`, and the beginning of `gc_gfxdec0`, lines 1890-2944: GCEA DRAM/IO arbitration and address decoding, TCP/TCI defaults, graphics and compute shader program/user-data defaults, CP/CPC/CPC HQD queue-management defaults, dynamic power/thermal stubs, cache/TCP/GDS processor defaults, and early DB/PA/CB viewport/scissor/render-state defaults.

The macros do not encode register addresses or bit masks. Those are supplied by paired generated headers such as `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time flow is limited to the include guard:

- `#ifndef _gc_10_1_0_DEFAULT_HEADER`
- `#define _gc_10_1_0_DEFAULT_HEADER`

The closing `#endif` is outside the requested range because the full header continues through line 6028. Consumers decide when and whether to write these defaults to hardware registers; this header only provides constants.

## State and Data Model

The data model is a flat compile-time table of register reset values partitioned by GC hardware address block. The values represent hardware-facing state rather than software-owned state. Important state families visible here include:

- SDMA engine defaults for two engines and multiple queues per engine: base/rptr/wptr registers, doorbell offsets, IB controls, AQL controls, context status, preemption controls, CSA addresses, watermark registers, and mid-command recovery dwords.
- Graphics hub and VM defaults: invalidate engine sem/request/ack registers, address ranges, VM context page table base/start/end pairs, fault status/address registers, cache/TLB controls, protection-fault defaults, and shared aperture/location state.
- Graphics pipeline defaults: GRBM, CP, PA/VGT/WD/GE, SQ/SQC/SPI/SX, TCP/TCI, DB/CB/GB, GDS, and early `gc_gfxdec0` render/scissor/viewport state.
- Memory, fabric, and arbitration defaults: GCEA DRAM and IO client-to-group maps, priorities, queueing, urgency, address decoding, channel/bank configuration, request controls, credits, and cache-control defaults.
- Queue and scheduler defaults: CP/CPC/MEC controls, HQD queue registers, IB/ring pointer defaults, queue thresholds, preemption, EOP/interrupt state, and doorbell-related registers.

Most defaults are `0x00000000`, but non-zero values capture important reset policy, such as SDMA power/control defaults, SDMA ring control values, queue/context status seeds, GB address configuration, shader masks, wave ID limits, cache/UTCL controls, arbitration maps, macro-tile modes, and viewport/scissor mask defaults.

## Dependencies

This header has no `#include` directives and depends only on the C preprocessor. It is not useful alone for register programming because it lacks register offsets, field masks, and register access helpers.

Visible repository dependency context:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c` includes `gc/gc_10_1_0_default.h` together with `gc_10_1_0_offset.h` and `gc_10_1_0_sh_mask.h`.
- The matching offset and sh/mask headers in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/` define the register addresses and fields that correspond to these default macros.
- Adjacent generation headers such as `gc_9_0_default.h` and `gc_10_3_0_default.h` provide similar generated default-value tables for related ASIC generations; consumers must use the generation-matched set.

Driver code typically combines these constants with AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, and generation-specific register offset macros. This chunk itself does not reference those helpers.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants are generated hardware defaults; changing a value or associating it with the wrong ASIC generation can silently alter low-level GPU initialization, power behavior, VM invalidation, ring setup, cache policy, or graphics pipeline reset state.

The macro names are globally visible preprocessor symbols. Including multiple default headers for different GC generations in the same translation unit could create collisions for common names such as `mmCP_MEC_CNTL_DEFAULT` or `mmDB_RENDER_CONTROL_DEFAULT`.

Defaults are raw integers with no type, width validation, address binding, or semantic checking. A caller can use a default for the wrong register, apply it with the wrong mask, or use it on unsupported hardware without a compile-time error.

Many blocks contain repeated per-engine, per-queue, per-context, or per-viewport patterns. Repetition makes off-by-one and copy/paste mistakes easy in downstream code, especially for SDMA0 versus SDMA1, VM invalidate engine numbers, VM context numbers, shader stages, and GFX/RLC queue variants.

Several non-zero defaults encode policy-sensitive state: power gating and clock controls, VM/TLB invalidation controls, SDMA context/ring controls, cache controls, shader resource defaults, arbitration priorities, and memory address decoding. Treating these as arbitrary reset values without matching the offset and field mask headers may cause hangs, bad memory routing, stale translations, or command processor/SDMA queue failures.

## Unresolved Cross-Chunk References

- `gc_gfxdec0` starts at line 2882 and continues after line 2944. The chunk ends after `mmPA_SC_VPORT_SCISSOR_7_BR_DEFAULT`, before later viewport/scissor entries and the rest of the graphics context defaults.
- The include guard closes after the requested range; this chunk alone is not a complete standalone header.
- Later address blocks after line 2944 include additional graphics, user-config, compression, GL/cache, performance, RLC, power, hypervisor, indirect, and indexed register defaults that are not visible here.
- Any full-file inventory must merge this chunk with subsequent chunks to avoid treating `gc_gfxdec0` as complete.
- Consumer behavior is only partially visible from this header. The exact initialization order, masks applied to defaults, and ASIC-conditional use sites must be resolved in AMDGPU source files such as `gfxhub_v2_0.c` and related GC/SDMA/GFX initialization code.
