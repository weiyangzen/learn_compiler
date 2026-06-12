# Chunk Research: chunk_d6a5321c5bd8_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 14903-17378

## Scope

This chunk is a middle slice of the generated GC 10.3.0 shader/command-processor shift-mask header. It contains C preprocessor constants only: `*_SHIFT` values and `*_MASK` bit masks for named hardware register fields. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The requested range starts inside `SPI_SHADER_REQ_CTRL_VS`, after its `SOFT_GROUPING_EN__SHIFT` line from the previous chunk, and ends inside `CP_SUSPEND_CNTL`, before three remaining masks. Most complete content in between covers SPI shader program/user-data registers for VS/GS/ESGS/HS/LSHS paths, compute dispatch/programming registers, and the `gc_cppdec` command-processor address block.

## APIs And Data Defined

- The API surface is macro-only. Consumers include this header and use symbols named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` to pack, update, or decode fields in 32-bit MMIO register values.
- The visible range contains 2,152 `#define` lines. These are data constants with no storage allocation beyond preprocessor substitution.
- The first visible macros finish most of `SPI_SHADER_REQ_CTRL_VS`: request count, grouping timeout, hard-lock, producer lockout, global scanning, and allocation throttling field shifts/masks.
- SPI shader register families include:
  - `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, `SPI_SHADER_PGM_RSRC2_GS_VS`, `SPI_SHADER_PGM_RSRC3_GS`, and `SPI_SHADER_PGM_RSRC4_GS`.
  - HS equivalents such as `SPI_SHADER_PGM_RSRC1_HS`, `SPI_SHADER_PGM_RSRC2_HS`, `SPI_SHADER_PGM_RSRC3_HS`, and `SPI_SHADER_PGM_RSRC4_HS`.
  - Program-address and checksum registers such as `SPI_SHADER_PGM_LO_GS`, `SPI_SHADER_PGM_HI_GS`, `SPI_SHADER_PGM_LO_ES_GS`, `SPI_SHADER_PGM_HI_LS_HS`, and `SPI_SHADER_PGM_CHKSUM_GS/HS`.
  - 32 full-width `SPI_SHADER_USER_DATA_GS_*` registers and 32 full-width `SPI_SHADER_USER_DATA_HS_*` registers, plus user-data address low/high registers and four 7-bit user accumulator registers for VS, ESGS, and LSHS.
  - Request-control blocks `SPI_SHADER_REQ_CTRL_ESGS` and `SPI_SHADER_REQ_CTRL_LSHS`, with the same grouping, lockout, global scanning, and allocation-throttling field shape as VS.
- Compute register families include dispatch dimensions and starts (`COMPUTE_DIM_*`, `COMPUTE_START_*`), full/partial thread counts, pipeline/perf enable flags, program address/scratch address registers, resource descriptors `COMPUTE_PGM_RSRC1/2/3`, `COMPUTE_VMID`, `COMPUTE_RESOURCE_LIMITS`, CU destination masks per shader engine, static thread-management masks per SE/SA, temporary-ring sizing, restart coordinates, request control, relaunch payload/status fields, wave-restore addresses, 16 full-width `COMPUTE_USER_DATA_*` registers, and dispatch tunnel/end/nowhere registers.
- The command-processor block begins at the explicit comment `addressBlock: gc_cppdec` and includes masks for EOPQ wait timing, CPC MGCG sync timing, CPC interrupt address/info/PASID/context id, virtualization status, GFX error bits, UTCL1 controls and errors, ring-buffer base/control/read-pointer/write-pointer registers, interrupt control/status registers for main and rings 0-2, F32 interrupt/status/disable registers for ME/PFP/CE/MEC1/MEC2, power and memory sleep controls, ECC first occurrence reporting, EDC mode/config, priority counters, program-counter and interrupt-routine start registers, context limits, VMID reset/preempt/status, PQ doorbell status, CPC suspend context-save layout, OS pipe selection, and suspend/resume request/control fields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver control flow indirectly through register access helpers and packet setup code that assemble bitfields before MMIO writes or decode MMIO reads after interrupts, faults, preemption, suspend/resume, or queue events.

Typical consuming flow:

1. An AMDGPU source file includes `gc_10_3_0_sh_mask.h` together with the matching offset/header definitions.
2. Driver code reads or builds a 32-bit register value.
3. A field value is shifted by a `__SHIFT` macro and constrained or selected by the corresponding `_MASK` macro, often through generated register-update helper macros.
4. The resulting value is written to a GC, SPI, compute, CP, CPC, CPF, CPG, ME, PFP, CE, or MEC register, or an interrupt/error/status value is decoded using the masks.

Because the range is a generated field map, the observable branch and sequencing behavior lives in consumers, not here.

## State And Data Effects

- This chunk has no mutable C state, no memory allocation, and no direct hardware side effects.
- Constants in the shader-programming section affect how consumers configure graphics shader stages: scratch enablement, user SGPR count, traps/exceptions, LDS size, VGPR/SGPR counts, WGP mode, memory ordering, forward progress, CU enable masks, wave limits, group FIFO depth, user-data payloads, and request allocation throttling.
- Constants in the compute section affect dispatch state: grid dimensions, start/restart coordinates, partial thread groups, cache-invalidation flags, program and scratch base addresses, resource usage, VMID, CU targeting, temporary ring sizing, relaunch payloads, wave restore addresses, and compute user data.
- Constants in the CP/CPC section affect queue and command processor state when used by consumers: ring buffer setup, write/read pointer addresses, doorbell ranges and status, VMID reset/preempt state, interrupt enables/status, UTCL1 error handling, ECC/EDC reporting, power gating/sleep control, context limits, priority counters, and suspend/resume context-save layout.
- Several fields are full-width `0xFFFFFFFFL` payload masks; others use narrow one-bit or packed multi-bit masks. Correct consumers must still shift and mask values consistently because the header does not enforce range validity.

## Dependencies

- Known local includers of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.
- Register offsets and base indexes are defined in neighboring generated GC 10.3.0 offset/header files. This chunk only supplies bit positions and masks, not MMIO addresses.
- Consumers depend on AMDGPU register helper macros and functions such as bitfield update/read wrappers, `RREG32`/`WREG32`-style MMIO accessors, and token-pasting register tables in the relevant GC, SDMA, GFXHUB, KFD, and SMU paths.
- Semantics also depend on the GC 10.3.0 hardware register specification or generator database. The header names expose intended field roles but not legal value ranges beyond the mask width.
- Similar macros exist in other ASIC headers (`gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, `gc_12_0_0_sh_mask.h`, and older GCA headers), but those are different hardware contracts and should not be treated as authoritative for this file.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A wrong shift or mask compiles cleanly but can program the wrong bits in shader resources, compute dispatch state, queue control, interrupt routing, error handling, or suspend/resume state.
- Shift/mask pairs must remain synchronized. For example, a field with shift `0x10` and mask `0xFFFF0000L` relies on consumers placing a 16-bit value in the high halfword.
- Token-pasting consumers require exact macro names. Renaming, re-casing, or changing a stage suffix such as `_GS`, `_HS`, `_ESGS`, `_LSHS`, `_RING0`, `_MEC1`, or `_MEC2` can break builds even if the number is unchanged.
- Many repeated blocks are intentionally near-identical: `SPI_SHADER_USER_DATA_GS_0..31`, `SPI_SHADER_USER_DATA_HS_0..31`, `COMPUTE_USER_DATA_0..15`, ring 0-2 interrupt masks/statuses, ME1/ME2 pipe interrupt masks/statuses, and MEC1/MEC2 interrupt/disable fields. Automated duplicate detection must distinguish expected register-family repetition from copy/paste errors.
- Some masks cover reserved or obsolete fields (`COMPUTE_MISC_RESERVED`, `CP_ECC_FIRSTOCCURRENCE_RING*__OBSOLETE`, and `COMPUTE_DISPATCH_INITIATOR__RESERVED`). Callers must preserve hardware-required reserved-bit behavior; this header does not say whether reserved bits should be written as zero, preserved, or ignored.
- The chunk begins and ends in the middle of register descriptions. Local completeness checks will incorrectly flag `SPI_SHADER_REQ_CTRL_VS` and `CP_SUSPEND_CNTL` unless neighboring chunks are included.
- The `L` suffix on masks is part of the generated C literal style. Reformatting tools should preserve unsigned-width behavior expected by kernel C bit operations.

## Unresolved Cross-Chunk References

- The first field of `SPI_SHADER_REQ_CTRL_VS`, `SOFT_GROUPING_EN__SHIFT`, is before line 14903; this chunk contains its mask but not its shift definition.
- `CP_SUSPEND_CNTL__SUSPEND_ENABLE_MASK`, `CP_SUSPEND_CNTL__RESUME_LOCK_MASK`, and `CP_SUSPEND_CNTL__ACE_SUSPEND_ACTIVE_MASK` are immediately after line 17378, outside this requested range.
- The file-level include guard, license, earlier GC register field groups, later CP/DDID/IQ and remaining GC register fields, and final `#endif` are outside this chunk.
- The matching offset definitions, address-base definitions, and all runtime register access code are outside this range, so absolute MMIO addresses and exact programming sequences cannot be verified here.
- Hardware-specific legal values, reset values, write-one-to-clear behavior, reserved-bit policy, and generated-source provenance are not visible in the chunk and require the ASIC register database or consuming driver code.
