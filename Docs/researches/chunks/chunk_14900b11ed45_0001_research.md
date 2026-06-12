# Chunk Research: chunk_14900b11ed45_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`
Line range: 1-2945

## Scope

This chunk is the opening slice of the generated GC 10.3.0 default-value header. It contains the AMD MIT-style license, opens the `_gc_10_3_0_DEFAULT_HEADER` include guard, and defines generated C preprocessor constants for reset/default values of Graphics Core registers.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, or register offsets. Visible address blocks cover SDMA0 and SDMA1, GRBM, CP decode, primitive assembly, SQ/SPI shader blocks, texture/data-share/render-backend blocks, GCEA/RMI/GCR/UTCL1, GCVM L2 and context programming, shared GCVM aperture controls, shader-stage and compute state, CP packet processor and HQD state, DIDT/CAC/throttle controls, TCP watches, GDS partitioning, and the beginning of `gc_gfxdec0` context/render state. The chunk ends mid-`gc_gfxdec0` viewport-register sequence after `mmPA_CL_VPORT_XOFFSET_15_DEFAULT`; the remaining viewport 15 fields and later context defaults are outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>_DEFAULT`, plus the include guard macro.
- Lines 1-2945 contain 2,827 `#define` directives: 2,826 default-value macros plus the include guard.
- The default macros hold 32-bit literal reset/default values, for example `mmSDMA0_POWER_CNTL_DEFAULT 0x40000050`, `mmGRBM_CNTL_DEFAULT 0x00000018`, `mmGCVM_L2_CNTL_DEFAULT 0x00080602`, `mmCP_HQD_PERSISTENT_STATE_DEFAULT 0x0be05301`, and `mmPA_SC_RASTER_CONFIG_DEFAULT 0x2a00126a`.
- There are no address or bitfield definitions here. Register offsets are supplied by `gc_10_3_0_offset.h`, while masks and shifts are supplied by `gc_10_3_0_sh_mask.h`.

Major visible register families include:

- SDMA0 and SDMA1 defaults: global timestamp, power/clock/control, chicken bits, GB address config, status/EDC/atomic/UTCL1/TLBI state, scratch/timestamp/queue reset, and per-ring queue defaults for GFX, PAGE, and RLC0-RLC7. Most queue base, pointer, doorbell, CSA, and mid-command defaults are zero; ring-control and polling/AQL controls have nonzero defaults such as `0x80840000`, `0x80040000`, `0x00403000`, and `0x00004000`.
- GRBM and CP decode defaults: graphics register bus manager control/status/trap/scratch fields and command processor status, free-count, instruction pointer, queue threshold, ROQ/STQ/MEQ availability, and micro-engine control defaults.
- Geometry, raster, shader, and texture blocks: PA/VGT/WD/GE setup, SQ/SQC/LDS/thread-trace/watch defaults, SPI/SX shader-processor limits and lifetime counters, TD/TA texture defaults, and TC/TCP status/watch/perf filter defaults.
- Memory and cache fabric blocks: GDS control/protection defaults, DB/CB/render-backend cache and watermark defaults, GCEA arbitration and priority maps, RMI XBAR/UTCL1/scoreboard defaults, GCR/PMM controls, UTCL1 controls, GCVM L2 controls, GCVM context registers, invalidation engines, and shared VM aperture/FB/AGP/system-address defaults.
- Shader-stage and compute register defaults: PS/VS/GS/HS/LS shader program addresses/resources/user-data/accumulator defaults, compute dispatch dimensions, dispatch packet/scratch/program addresses, resource limits, per-SE thread-management masks, relaunch/wave restore fields, and compute user data.
- CP packet processor and HQD defaults: RB bases, controls, read/write pointers, doorbell ranges, VMIDs, interrupts, ECC, priorities, context counts, suspend/DDID/HPD/HQD state, DMA watch registers, timestamp offsets, CP GCR/soft-reset controls, SPI scheduling/resource-reserve registers, and compute HQD queue/EOP/context-save defaults.
- Power and partitioning defaults: DIDT indirect access, GC CAC/EDC/throttle/hysteresis controls, GDS VMID base/size/GWS/OA/ctxsw registers, and early `gc_gfxdec0` depth/color/scissor/viewport/raster/context defaults.

## Control Flow

There is no runtime control flow in this header. It affects execution only through macro expansion in consuming C code.

The typical consuming flow is:

1. A GC 10.3.0 implementation file includes `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, and this default header.
2. The driver reads a register, starts from a generated `mm<REGISTER>_DEFAULT`, or combines both.
3. `REG_SET_FIELD`/`REG_GET_FIELD` and SOC15 register helpers use the matching offset and mask headers to write or interpret hardware registers.
4. The resulting values initialize or restore hardware state during GPU bring-up, VM hub setup, queue setup, reset, suspend/resume, or fault handling.

A concrete visible consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, which includes this header and uses defaults such as `mmGCVM_L2_CNTL3_DEFAULT`, `mmGCVM_L2_CNTL4_DEFAULT`, `mmGCVM_L2_CNTL5_DEFAULT`, and protection-fault enable default fields while programming the GCVM/GFXHUB path.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to seed or compare hardware register state.
- Consumer-visible state includes SDMA rings and queue state, CP/MEC/HQD queue state, command processor interrupts and doorbells, shader dispatch/user-data registers, compute dispatch registers, graphics context registers, GCVM L2/context/invalidation state, GDS VMID partitioning, cache/arbiter/watermark controls, render-backend/depth/color state, and performance/watch/debug counters.
- Many zero defaults are semantically meaningful: they represent disabled queues, unmapped bases, inactive watchpoints, cleared status, empty user data, and reset context state.
- Nonzero defaults encode hardware reset policy. Examples include SDMA control/status defaults, CP/HQD queue-control defaults, VM context enable/default values, GDS size and GWS allocation defaults, raster config, and cache/arbitration tuning constants.

## Dependencies

- Direct include observed in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`.
- Matching register offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`.
- Matching field-definition dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`.
- Register access depends on SOC15/AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_FIELD15`, and field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- Neighbor generated default headers such as `gc_10_1_0_default.h` and `gc_9_0_default.h` define related ASIC contracts. They are useful for comparison, but this file is the GC 10.3.0-specific default contract.
- The authoritative generator or register database is outside this chunk; this file should be treated as generated hardware data rather than hand-authored policy code.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a default literal can silently alter hardware initialization while preserving compilation.
- Macro names are part of the API. Token-pasting or direct consumers depend on exact `mm` prefixes, register names, instance numbers, and `_DEFAULT` suffixes.
- Offset, mask, and default headers must remain synchronized by ASIC generation. A default macro from this header paired with a register or field definition from another GC revision can produce plausible but wrong programming.
- Repeated SDMA queue blocks and VM/context/invalidation blocks are intentionally regular. Copy/paste or generated-index mistakes can compile while applying one queue/context's default to another hardware instance.
- Many aliases and repeated values are expected because large groups reset to zero or share default policy. Duplicate-value checks are not sufficient to identify errors.
- This chunk is not a standalone complete header: the include guard closes later in the file, and the requested range cuts through the `gc_gfxdec0` block after `mmPA_CL_VPORT_XOFFSET_15_DEFAULT`.
- Manual edits are high risk. Regeneration from the hardware register source is safer unless a patch explicitly documents a hardware-default correction.

## Unresolved Cross-Chunk References

- The rest of `gc_10_3_0_default.h` after line 2945 contains the remaining viewport 15 defaults (`YSCALE`, `YOFFSET`, `ZSCALE`, `ZOFFSET`), user clip-plane defaults, later SPI input/control, context, and other GC defaults, plus the closing `#endif`.
- Field-level meaning for each default requires `gc_10_3_0_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require `gc_10_3_0_offset.h` and SOC15 base-address machinery, which are outside this chunk.
- Runtime behavior is implemented in consumers such as GFXHUB, SDMA, GFX/CP/MEC, VM, reset, power-management, and queue setup code; this chunk only supplies generated default constants.
- The hardware register generator or database that explains block order, omitted defaults, and specific nonzero reset values is not visible in this chunk.
