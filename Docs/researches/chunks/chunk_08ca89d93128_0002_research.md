# Chunk Research: chunk_08ca89d93128_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`
Line range: 2491-4980

## Scope

This chunk is a generated AMD GC 12.0.0 register-offset header segment. It contains only C preprocessor constants and address-block comments; there are no functions, structs, enums, local includes, branches, loops, or executable statements.

The range starts inside `gc_gfx_cpwd_cpwd_pfonly_gccacdec` from the prior chunk, at `regPWRBRK_STALL_PATTERN_3_4_BASE_IDX`, and then covers the tail of GC CAC/throttle/EDC/DIDT/power-brake definitions. It proceeds through EA, GCR/PMM, UTCL2/GCVM shared and per-context registers, CP graphics and HQD blocks, PF/VF and PF-only CP/GCR blocks, GFX user registers, and the beginning of the CP RS64/MES/MEC block. The chunk ends mid-pair at `regCP_MEC_GP1_HI`; its `_BASE_IDX` macro is outside the requested range.

The visible slice has 2,402 `#define reg...` lines: 1,201 register offset macros and 1,201 `_BASE_IDX` macros. The equal count is incidental because the first visible line is a base-index macro whose offset is in the previous chunk, while the last visible line is an offset macro whose base-index macro is in the next chunk.

## APIs And Definitions

The public API surface is the generated macro namespace:

- `reg<REGISTER>` offset constants, such as `regGC_CAC_IND_INDEX 0x1bce`, `regGCVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32 0x1628`, `regCP_HQD_ACTIVE 0x1fab`, and `regCP_MES_PRGRM_CNTR_START 0x2800`.
- Matching `reg<REGISTER>_BASE_IDX` constants, used by AMDGPU register-address helpers to select the correct base segment before adding the offset.
- Address-block comments that identify generated decode regions and their block base addresses, such as `gc_gfx_cpwd_gcutcl2_gcvml2vcdec` at `0xa210` or `gc_gfx_cpwd_cpwd_cprs64dec` at `0x32000`. These comments are not C symbols, but they are important metadata for reviewing generated map boundaries.

Major visible block groups are:

- Continued `gc_gfx_cpwd_cpwd_pfonly_gccacdec`: power throttling, EDC/PCC/PWRBRK/DIDT stall patterns, hysteresis/status/performance counters, GC EDC clock monitoring, CAC soft control, per-block CAC weights, and indirect CAC index/data access.
- `gc_gfx_cpwd_gc_ea_cpwd_gceadec` and `gc_gfx_cpwd_gc_ea_se_gceadec`: EA SDP arbitration, priority, credits, tag/VCC/VCD reserves, request control, misc/status registers, CPWD backdoor credit/data controls, and SDP enable registers.
- `gc_gfx_cpwd_cpwd_gcrdec` and PF-only GCR: GCR PIO/general command controls plus PMM control/status registers.
- `gc_gfx_cpwd_gcutcl2_*`: shared PF/VC and VML2 PF/VC VM controls, including MMIO/DRAM aperture registers, AGP/top-of-memory registers, fault controls/status, VM L2 control, protection fault defaults, fault counters, cache invalidation controls, bank select, L2 context mapping, per-context page-table base/start/end, fault-default addresses, dummy page settings, invalidation requests/acks, performance counters, and translation-bypass/override controls.
- `gc_gfx_cpwd_cpwd_cppdec`: CP front-end, ring buffer, interrupt, VMID/preemption, doorbell, UTCL1, ECC/debug, microcode start, context, HQD graphics queue, DMA watchpoint, timestamp, SDMA command-stream, soft reset, and CPC/CPF/CPG controls.
- `gc_gfx_cpwd_cpwd_cpphqddec`: compute HQD/HPD queue descriptor state, queue base/read/write pointers, doorbell/control/status, EOP/IB/control registers, dequeue requests, and inactive/status reporting.
- `gc_gfx_cpwd_cpwd_gfxdec0`: context and draw-path registers for coherent destination bases, CP pipe/ring/VMID, VGT draw/DMA/tessellation/event state, and GE/VGT controls.
- `gc_gfx_cpwd_cpwd_pfvf_cpdec` and `gc_gfx_cpwd_cpwd_pfvf_grbmdec`: PF/VF-visible CP MEC/ME controls, 64 `regCP_UNMAPPED_QUEUE*` entries, unmapped doorbell/bank registers, and GRBM GFX selector/nowhere registers.
- `gc_gfx_cpwd_cpwd_pfonly_cpdec` and `gc_gfx_cpwd_cpwd_pfonly_cpphqddec`: PF-only fetcher/DFY command/data registers and HPD ROQ/status aliases.
- `gc_gfx_cpwd_cpwd_gfxudec`: user-mode CP and graphics registers, including EOP completion/fence addresses, pipe stats and VGT counters, streamout buffer state, draw/index/event controls, scratch registers, ordered-context identifiers, event write status, VGT primitive/index/instance configuration, tessellation, GS/ES/HS/LS controls, and primitive ID reset.
- `gc_gfx_cpwd_cpwd_cprs64dec`: CP MES and MEC RS64 control state, including program counter and interrupt routine starts, trap/vector/control/status registers, local instruction and scratch apertures, interrupt data registers, data-cache apertures, metadata control, MEC timer compare registers, and the beginning of MEC general-purpose register pairs.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU/DRM code that token-pastes symbolic register names into offset and base-index macros.

The typical consuming flow is:

1. A GC 12.0.0 source file includes this offset header and the matching mask/shift header.
2. A register-list or accessor macro names a register once and expands both `reg<name>` and `reg<name>_BASE_IDX`.
3. AMDGPU register helpers combine the base segment selected by `_BASE_IDX` with the numeric offset.
4. The resulting MMIO address is read, written, polled, or stored in register tables.

This chunk can change driver behavior only indirectly: wrong constants send later CP, VM, HQD, GCR, GFX, performance, or power-management accesses to the wrong hardware register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants represent static hardware register identity for GC 12.0.0.
- `_BASE_IDX` values are visible as both `0` and `1`; the value is part of address construction and must stay paired with the corresponding offset macro.
- Hardware state affected by consumers includes command processor queue/ring state, VM/L2 translation state, page-table and fault handling state, EDC/CAC/power throttling state, EA SDP credits and arbitration, GCR/PMM controls, PF/VF queue visibility, GFX draw/context state, user-visible counters, and RS64/MES/MEC firmware/control state.
- Several names intentionally alias the same offset, for example `regCP_RB0_BASE` and `regCP_RB_BASE`, `regCP_RINGID` and `regCP_CP_PIPEID`, `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS`, plus phased `regCPG_RCIU_CAM_DATA*` aliases.

## Dependencies

- This header depends on the generated AMD GC register naming convention used by AMDGPU register tables and MMIO helpers.
- Field-level semantics are outside this file; consumers need the sibling GC 12.0.0 mask/shift header, hardware documentation, or generated register database to interpret individual bits safely.
- Absolute MMIO addresses require external base-address tables/macros. This chunk provides offsets and base indices only, not the segment base values.
- CP, MES/MEC, VM, queue, interrupt, performance-counter, and power-management code elsewhere in the AMDGPU driver consumes these symbols through register-list macros or direct register access helpers.
- Neighboring ASIC offset headers for other GC versions are useful for comparison, but this file is the GC 12.0.0-specific contract and should not be mechanically normalized against another version without generator support.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A one-value offset or `_BASE_IDX` drift can compile cleanly while redirecting MMIO to unrelated hardware.
- Every register offset normally has a matching `_BASE_IDX`, but this chunk is not self-contained: line 2491 is the base-index half of a pair started before the chunk, and line 4980 is the offset half of a pair completed after the chunk.
- Token-pasting consumers require exact macro names. Renaming aliases or changing suffix order can break compilation even when numeric offsets are unchanged.
- Duplicate offsets are often intentional compatibility aliases. Deduplication or "cleanup" of apparent repeats would be unsafe.
- Repeated families such as `regCP_UNMAPPED_QUEUE0` through `regCP_UNMAPPED_QUEUE63`, `regGCVM_CONTEXT0` through `regGCVM_CONTEXT15`, performance-counter low/high pairs, and `regCP_MES_DC_APERTURE0` through `regCP_MES_DC_APERTURE15` rely on strict numeric progression.
- The mixed base-index values across adjacent address blocks are significant. Copying a block of macros between base-index domains would compile but target the wrong register aperture.
- Address-block comments are metadata, not enforced by the compiler. If generation loses or misplaces a comment, reviewers may misunderstand block ownership even though C preprocessing still succeeds.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `gc_gfx_cpwd_cpwd_pfonly_gccacdec`, including the offset macro for `regPWRBRK_STALL_PATTERN_3_4` whose `_BASE_IDX` is the first visible line here.
- Next chunk: `regCP_MEC_GP1_HI_BASE_IDX`, the remainder of the `gc_gfx_cpwd_cpwd_cprs64dec` MEC general-purpose register pairs, later CP RS64/MES/MEC definitions, and the eventual close of the generated header.
- External mask/shift definitions are required to know bit layouts, reset values, access widths, write-one-clear behavior, or reserved-bit requirements for any register named here.
- Runtime read/write ordering, locking, polling, and firmware handoff rules are not visible in this offset-only chunk and must be resolved from the AMDGPU consumers.
