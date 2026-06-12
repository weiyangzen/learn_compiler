# Chunk Research: chunk_a12febc292c2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 17379-19908

## Scope

This chunk is a middle slice of the generated GC 10.3.0 register shift/mask header. It contains C preprocessor definitions for hardware register bitfields only: `*_SHIFT` constants give bit positions and `*_MASK` constants give the corresponding masked bit ranges. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the already-open `CP_SUSPEND_CNTL` register group, so the `SUSPEND_MODE` field and the shift definitions for `SUSPEND_ENABLE`, `RESUME_LOCK`, and `ACE_SUSPEND_ACTIVE` are in the prior chunk. It then covers command processor, shader processor input, compute HQD, power/throttle, TCP, and GDS field definitions before entering `gc_gfxdec0`. The range ends after the first two `DB_DEPTH_VIEW` shift definitions, leaving the rest of that register's shifts and all masks to the next chunk.

## APIs And Data Defined

- The public surface is the macro namespace exported by this generated header. Consumers include names like `CP_GFX_HQD_CNTL__RB_BUFSZ__SHIFT` and `CP_GFX_HQD_CNTL__RB_BUFSZ_MASK` in register-update macros.
- This chunk has 2,159 visible `#define` lines across 351 visible register names: 1,079 `*_SHIFT` macros and 1,080 `*_MASK` macros. The extra mask comes from the chunk starting after the beginning of `CP_SUSPEND_CNTL`.
- The CP/CPC portion defines DDID base/control/count fields, graphics HPD status/control/fence fields, graphics MQD/HQD ring and queue fields, CE HQD fields, DMA watchpoint registers 0-3, watchpoint status, JT status, RB active/status/doorbell fields, timestamp offsets, UTCL1 status fields, soft reset, SD controls, and CPC graphics control.
- The `gc_spipdec` block defines SPI arbitration and debug fields: pipe ordering and cycle allocation, per-pipe work-conservation percentages, wave debug/trap controls, compute queue reset, CU resource reservation masks and enable bits for CU groups 0-9, compute wavefront context-save sizing, feature controls, and shader resource-limit controls.
- The `gc_cpphqddec` block defines compute HQD and HPD fields: ROQ offsets, queue state/status, UTCL1 error reporting, MQD base/VMID/persistent state, queue priority/quantum, packet queue base/read/write/doorbell/control, IB base and timers, dequeue and offload controls, semaphores, messages, atomics, HQ scheduler/status/control, EOP buffer and events, context-save layout, GDS resource state, error reporting, AQL/DDID status, and dequeue status.
- The `gc_didtdec` block provides indirect DIDT index/data and auto-increment field definitions.
- The `gc_gccacdec` block defines clock/power/EDC/CAC and throttle fields, including aggregate bounds, soft controls, EDC control/status/threshold/overflow, throttle control and status, performance counters, stretch/hysteresis controls, and CAC/SE indirect index/data fields.
- The `gc_tcpdec` block defines TCP watchpoint address/control fields, UTCL0 status, and performance-counter filter/filter-enable/filter2 bitfields.
- The `gc_gdspdec` block defines GDS VMID base and size fields for VMIDs 0-15, GWS allocation fields for VMIDs 0-15, OA allocation fields for VMIDs 0-15, GWS reset fields, OA reset mask/reset fields, enhancement and CGPG restore fields, context-switch counters/status for CS/GFX/VS/PS/GS, PS context-switch index, and memory-clean start/finish bits.
- The first `gc_gfxdec0` definitions appear at the end: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, and the beginning of `DB_DEPTH_VIEW`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data used by C code that reads, writes, or modifies MMIO registers.

The typical consuming flow is:

1. A GC 10.3.0 source file includes `gc_10_3_0_offset.h` for register offsets and this `gc_10_3_0_sh_mask.h` file for bitfield layout.
2. Register access helpers use a field macro's mask and shift to compose, extract, or update a register value.
3. The resulting values are written through AMDGPU register helpers to program queues, doorbells, watchpoints, cache/TLB status controls, power throttling, GDS partitions, or DB state.

Because these constants feed token-pasting and bitfield-update macros, incorrect values alter downstream control behavior indirectly. For example, a wrong HQD ring-buffer mask can corrupt queue setup, and a wrong GDS VMID mask can isolate or expose the wrong GDS allocation range.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- State affected by consumers includes CP graphics and compute queue descriptors, ring-buffer pointers, doorbell offsets and enables, CE queue state, DMA/TCP watchpoint match controls, SPI arbitration and CU reservations, compute trap/debug state, UTCL error/status reporting, CAC/EDC throttling controls, GDS/GWS/OA per-VMID allocation state, context-save counters, GDS memory-clean state, and DB render/count/depth-view state.
- Most registers follow a strict field-pair invariant: each named field should have a `__SHIFT` and a matching `_MASK`. This chunk has deliberate boundary exceptions at `CP_SUSPEND_CNTL` and `DB_DEPTH_VIEW`.
- Several field groups reserve or expose unused bits through `UNUSED`, `RSVD`, or broad masks. These are still part of the generated ABI because consumers may preserve or explicitly clear them.
- Many CP/HQD addresses and pointer fields use alignment encoded in the shift and mask, such as address-low fields beginning at bit 2 or bit 6. Consumers rely on these constants to preserve required hardware alignment.

## Dependencies

- Direct include sites for this generated header include `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; offsets and masks must match the same ASIC generation.
- Register access depends on AMDGPU MMIO helper macros/functions outside this file, including helpers that combine offset constants with `*_MASK`/`*_SHIFT` definitions for read-modify-write operations.
- Closely related generated headers exist for other GC generations, such as `gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and `gc_12_0_0_sh_mask.h`. Similar macro names across generations are not proof that bit assignments are interchangeable.
- The authoritative source for these generated values is outside the chunk, likely AMD's register database/generation pipeline.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing one mask or shift can silently direct a field update to the wrong hardware bits while still compiling cleanly.
- Macro names are part of the API. Token-pasting consumers depend on exact register and field spelling, including suffixes such as `__SHIFT` and `_MASK`.
- Shift/mask pairs must remain internally consistent: the mask width and position should match the shift and field width. Boundary-split registers require cross-chunk validation before reporting missing pairs.
- Repeated blocks are intentional. Watchpoints 0-3, CU reservation groups 0-9, VMID/GWS/OA groups 0-15, and context-switch counters 0-3 reuse the same shape with instance-specific names.
- Wide masks such as full 32-bit data fields, high address halves, and `UNUSED` ranges should not be collapsed or removed; callers may rely on them for value construction or preservation.
- Address and pointer fields encode hardware alignment. Manual edits to low-bit shifts or masks can break ring pointers, fence/report addresses, MQD bases, EOP buffers, context-save locations, or DDID bases.
- Power and throttle fields in `gc_gccacdec` are high-risk because incorrect masks can affect clock/power behavior rather than merely status reporting.
- GDS/GWS/OA per-VMID fields are high-risk for isolation. Off-by-one VMID names or copied masks can assign memory or ordered-append/GWS resources to the wrong VMID.

## Unresolved Cross-Chunk References

- Lines before 17379 contain the beginning of `CP_SUSPEND_CNTL`, including its comment, `SUSPEND_MODE` shift/mask, and the missing shift definitions for the masks visible at this chunk start.
- Lines after 19908 contain the rest of `DB_DEPTH_VIEW`, including `SLICE_MAX`, read-only, `MIPID`, high-slice fields, and all masks for that register.
- The complete include guard, license, early SDMA/GC field definitions, and final `#endif` are outside this range.
- Offsets for these registers are not in this header; resolving absolute MMIO addresses requires the matching `gc_10_3_0_offset.h` and the AMDGPU register base logic.
- Runtime behavior cannot be established from this chunk alone. The code paths that program CP queues, KFD compute queues, SDMA, GFXHUB, SMU power management, GDS, SPI, TCP, and DB registers are in other source files.
