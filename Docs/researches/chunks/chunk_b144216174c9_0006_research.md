# Chunk Research: chunk_b144216174c9_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 12166-14711

## Scope

This chunk is a generated AMD GC 9.0 register field mask header segment. It exposes preprocessor constants for register bit positions and bit masks across command processor control, shader processor input/debug, compute queue/HQD state, DIDT/CAC/EDC power controls, TCP watch/cache controls, GDS resource/context-switch controls, RAS signatures, and the beginning of gfx DB/PA/CB render-state fields.

The slice starts in the middle of `CP_SD_CNTL` and ends in the middle of `CB_SHADER_MASK`, so both boundary registers are incomplete in this chunk.

## APIs And Entry Points

- The public API is a set of C preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are consumed by AMDGPU driver code that builds, extracts, or tests MMIO register values, typically alongside register address macros from sibling generated headers.
- There are no functions, types, inline helpers, storage definitions, or runtime entry points in this range.
- Address-block markers visible in comments partition the macro namespace:
  - `gc_spipdec`: `SPI_*` arbitration, compute/debug, trap, queue reset, CU reservation, context-save, and export arbiter fields.
  - `gc_cpphqddec`: `CP_HQD_*`, `CP_HPD_*`, and `CP_MQD_*` queue descriptor, doorbell, pointer, EOP, AQL, and error fields.
  - `gc_didtdec`: `DIDT_IND_INDEX` and `DIDT_IND_DATA`.
  - `gc_gccacdec`: `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, and `SE_CAC_*` power/current/throttling and indirect access fields.
  - `gc_tcpdec`: `TCP_WATCH*`, `TCP_GATCL1_*`, `TCP_UTCL1_*`, and `TCP_PERFCOUNTER_*` fields.
  - `gc_gdspdec`: `GDS_*` VMID, GWS, OA, reset, enhancement, and context-switch counter/status fields.
  - `gc_rasdec`: `RAS_*_SIGNATURE*`, signature control, and signature mask fields.
  - `gc_gfxdec0`: `DB_*`, `PA_SC_*`, `PA_SU_*`, and partial `CB_*` render-state fields.

## Control Flow

- No executable control flow exists; the file is declarative preprocessor data.
- The only ordering behavior is source inclusion order. Later macros may depend on earlier names only by naming convention, not by C expression references.
- Consumers generally follow this pattern outside the chunk: compose field values by shifting to `__SHIFT` and masking with `_MASK`, or decode register values by masking and shifting back.
- The source order mirrors hardware register blocks and register order. Repeated register families are laid out contiguously, for example `SPI_RESOURCE_RESERVE_CU_0` through `_15`, `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE`, and `GDS_PS0_CTXSW_CNT0` through `GDS_PS7_CTXSW_CNT3`.

## State And Data

- All state represented here is hardware register state, not software-owned memory.
- Command processor fields at the top of the range include reset gating and queue selection:
  - Partial `CP_SD_CNTL` fields for enabling IA, PA, RMI, EA and masks for CPF/CPG/CPC/RLC/SPI/WD/IA/PA/RMI/EA.
  - `CP_SOFT_RESET_CNTL` fields for compute-only, graphics-only, HQD, interrupt, and doorbell resets.
  - `CP_CPC_GFX_CNTL` fields for queue, pipe, ME selection, and validity.
- SPI state includes pipe arbitration, shader debug enables, compute pipe percentages, wave trap/stall controls, queue reset, CU resource reservation masks, wavefront context-save status/control, and export arbiter weights.
- HQD/MQD state models compute queue metadata and live queue operation: active/VMID/persistent state, priorities, queue quantum, PQ base/read/write pointers, doorbell control, PQ/IB/IQ/EOP controls, dequeue/offload/semaphore/message registers, AQL control, context-save address/size/offsets, GDS resource state, and detailed HQD error flags.
- DIDT/CAC/EDC state covers indirect index/data windows, CAC measurement windows and aggregation, clock-gating delays/overrides, DIDT enable/reset/power/weights, EDC enable/stall/throttle/overflow/rolling-delta, and droop controls.
- TCP state includes four watchpoint address/control triples, GATCL1 cache invalidate/force/reduction controls, UTCL1 GPUVM response/invalidation/status controls, and performance-counter filter fields.
- GDS state allocates VMID-specific base/size, GWS size/base, OA offset/size, bulk GWS reset bits for resources 0-63, targeted resource reset, OA reset masks by ME/pipe, enhancement controls, CGPG restore targeting, and read/write context-switch status/counters for CS, GFX, VS, PS0-PS7, and GS.
- RAS fields expose signature enable/mask and per-block signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- GFX render-state fields cover DB render control/count/depth/override/HTILE/depth-size/clear/base/info controls, scissor and clip rectangle coordinates, edge rules, hardware screen offset, target color mask, and the first two `CB_SHADER_MASK` output shifts.

## Dependencies

- Depends on the C preprocessor and inclusion from AMDGPU driver C/C++ compilation units.
- Depends on sibling GC 9.0 generated headers for register addresses, offsets, enum values, and possibly default values; this file supplies only bit positions and masks.
- Depends on AMD GC 9.0 hardware register definitions. The semantics of fields such as `FORCE_MISS`, `PRESERVE_COMPRESSION`, `DIDT_CTRL_EN`, `GWS_RESOURCE_RESET`, or `DOORBELL_EN` are hardware-defined and not explained by this header.
- Macro names are globally visible after include; there is no namespace isolation beyond the generated register-name prefixes.

## Risks And Edge Cases

- This file is generated-style hardware ABI data. Manual edits risk divergence from the authoritative register database and can silently misprogram hardware.
- Boundary incompleteness matters: `CP_SD_CNTL` lacks its first six shift definitions in this chunk, and `CB_SHADER_MASK` lacks most output shifts and all masks here.
- Bit masks use `L`-suffixed integer literals, including high-bit values such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. On unusual C ABIs where `long` width or signedness assumptions differ, consumers must handle promotion carefully.
- Many fields are marked `UNUSED`, `RSV`, or `RSVR`; consumers should preserve reserved bits unless the hardware programming guide says otherwise.
- Several fields are write-sensitive control bits or reset/invalidate triggers, including soft reset, queue reset, GWS/OA reset, UTCL1 invalidation, and cache force-miss controls. Incorrect use can hang queues, lose context, or perturb memory/cache behavior.
- Some related register families encode split addresses using low/high registers and alignment shifts, for example MQD, PQ report/poll, EOP, context-save, DB Z/stencil, HTILE, TA BC, and coherent destination base fields. Callers must combine these with the corresponding register address macros and alignment requirements outside this chunk.
- Repeated indexed families can invite off-by-one mistakes: compute shader pipes `CS0`-`CS7`, CU reservation registers `0`-`15`, VMIDs `0`-`15`, GWS resources `0`-`63`, and PS context-switch banks `0`-`7`.

## Unresolved Cross-Chunk References

- Lines before 12166 contain the start of `CP_SD_CNTL`, including the `CPF_EN`, `CPG_EN`, `CPC_EN`, `RLC_EN`, `SPI_EN`, and `WD_EN` shift macros.
- Lines after 14711 continue `CB_SHADER_MASK` with remaining output enable shifts and masks, followed by later `gc_gfxdec0` register fields.
- Register address definitions, enum values, packet programming logic, and users of these masks live outside this chunk, likely in adjacent generated `gc_9_0_*` headers and AMDGPU GC/KFD driver source files.
- Hardware sequencing constraints for reset, queue/HQD programming, GDS allocation, DIDT/CAC/EDC throttling, RAS signature capture, and DB/PA/CB render-state writes are not encoded here and must be resolved from driver code or AMD register documentation.
