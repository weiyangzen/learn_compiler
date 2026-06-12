# Chunk Research: chunk_a1bc7668e1a5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 17392-19845

## Scope

This chunk is a middle slice of the generated GC 10.1.0 shift/mask header. It contains data-only C preprocessor definitions for hardware register bitfields: each register comment is followed by `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The requested range starts in the `COMPUTE_USER_DATA_*` sequence at `COMPUTE_USER_DATA_3`, continues through most of the `gc_cppdec` command-processor address block, then starts the `gc_spipdec` SPI block. It ends inside the `SPI_RESOURCE_RESERVE_CU_6` register definition after the `WAVES__SHIFT` macro; the remaining `SPI_RESOURCE_RESERVE_CU_6` field/mask macros are outside this chunk.

The range contains 2,164 `#define` lines, 286 register/comment delimiters, four blank lines, and no functions, structs, enums, typedefs, or executable statements.

## APIs And Data Defined

- The public API surface is the generated macro namespace used by AMD GPU register access helpers. For each visible field, the `__SHIFT` macro gives the low bit position and the `_MASK` macro gives the unshifted bit mask in the 32-bit register word.
- The visible `COMPUTE_USER_DATA_3` through `COMPUTE_USER_DATA_15`, `COMPUTE_DISPATCH_END`, and `COMPUTE_NOWHERE` registers expose full-width `DATA` fields. `COMPUTE_DISPATCH_TUNNEL` exposes `OFF_DELAY` and `IMMEDIATE`.
- The `gc_cppdec` block covers command processor and queue-management fields: CP/CPC/CPG/CPF UTCL1 control/status/error fields, ring-buffer base/control/read/write pointers, doorbell ranges and controls, interrupt enable/status registers, ME/MEC pipe priority and VMID fields, context/preemption/suspend controls, DDID fields, graphics HQD/MQD fields, DMA watchpoint fields, jump-table status fields, RCIU CAM data, soft reset, and shader-debug enable controls.
- Ring-buffer and HQD control registers repeat a common field shape around `RB_BUFSZ`, `RB_BLKSZ`, `BUF_SWAP`, `MIN_AVAILSZ`, `MIN_IB_AVAILSZ`, `CACHE_POLICY`, `RB_VOLATILE`, `RB_NO_UPDATE`, `RB_EXE`, and pointer-write enables. GFX HQD forms add queue-specific fields such as `KMD_QUEUE`, `CE_HQD_NEQ_RB_HQD`, `DEQUEUE_REQ`, `MAPPED`, `QUEUE_IDLE`, and MQD control fields.
- Interrupt macros appear in generic and per-ring families: `CP_INT_CNTL`, `CP_INT_STATUS`, `CP_INT_CNTL_RING0..2`, `CP_INT_STATUS_RING0..2`, CPC interrupt control/status, and ME1/ME2 pipe interrupt control/status/debug blocks.
- DMA watchpoint macros define four watch slots with address, mask, VMID, read/write, any-VMID, and status-report fields.
- The `gc_spipdec` portion defines SPI arbitration, wave-control, graphics-debug trap configuration/mask/data, compute queue reset, and the beginning of per-CU resource reserve fields for VGPR, SGPR, LDS, waves, and barriers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when included by driver code that composes or extracts register fields.

Typical consuming flow is:

1. A GC 10.1.0 consumer includes `gc_10_1_0_offset.h` for register offsets and `gc_10_1_0_sh_mask.h` for field masks/shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask operations, or packet/register-table builders with a register name and field name.
3. Preprocessor token pasting resolves the requested field to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The resulting value is written to or read from MMIO, doorbell, packet, MQD, or queue-management paths.

Bad values in this chunk do not create C branches by themselves, but they can change driver behavior by enabling the wrong interrupt bit, extracting the wrong status bit, programming an invalid ring/HQD control value, or targeting the wrong queue/debug/watchpoint field.

## State And Data Effects

- The chunk itself has no mutable state, allocation, I/O, or side effects.
- Its constants are compile-time data for hardware state manipulation. Consuming code can use them to mutate CP ring state, HQD/MQD queue state, doorbell routing, VMID/preemption/suspend state, UTCL1 translation behavior, interrupt masks/status clears, DMA watchpoints, and SPI debug/resource controls.
- Many masks occupy high bits, including full-width masks such as `0xFFFFFFFFL` and sign-bit masks such as `0x80000000L`. Consumers must use unsigned-width-safe operations when composing values.
- Repeated blocks encode instance state. Examples include ring 0/1/2 interrupt fields, ME1/ME2 pipe fields, DMA watch slots 0-3, and SPI resource reserve CU slots. The instance number is part of the macro API.
- The `SHIFT` and `MASK` definitions are paired data. A field should be treated as valid only when both the shift and matching mask are available from this header as a whole; this chunk ends before the `SPI_RESOURCE_RESERVE_CU_6` pair set is complete.

## Dependencies

- Direct users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, `gfxhub_v2_0.c`, `sdma_v5_0.c`, `amdgpu_amdkfd_gfx_v10.c`, `nv.c`, `mxgpu_nv.c`, and KFD v10 queue/MQD files such as `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, and `kfd_device_queue_manager_v10.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; it supplies `mm...`/`reg...` addresses while this file supplies field packing constants.
- Field composition depends on AMD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, and related MMIO/packet helpers in the AMDGPU/KFD code.
- The macro names and numeric values are generated from the ASIC register database. Neighbor GC/GFX generation headers contain similar field names for other IP versions, but this file is the GC 10.1.0 contract.
- Hardware semantics are external to this header. The file names fields such as `CP_GFX_HQD_DEQUEUE_REQUEST__DEQUEUE_REQ`, `CP_SD_CNTL__SPI_EN`, or `SPI_GDBG_TRAP_CONFIG__TRAP_EN`, but it does not document programming sequences or legal values.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can silently program the wrong hardware field while still compiling.
- Macro spelling is an API. Token-pasting helpers depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names, including instance numbers and prefixes such as `CP`, `CPC`, `CPG`, `CPF`, and `SPI`.
- Repeated register families must stay internally aligned. Per-ring interrupt blocks and per-pipe ME/MEC blocks look very similar but have intentional differences, such as ring0 including resume/suspend fields where ring1/ring2 do not in this chunk.
- Some visible names look inconsistent because they mirror hardware naming, for example `ENABLE_OVERIDE_QUEUEID`/`OVERIDE_QUEUEID` in `CP_GFX_HPD_STATUS0`; spelling normalization would break consumers.
- Reserved fields are explicitly represented in several registers. Consumers or validation scripts must not drop `RSVD` macros if generated code expects them.
- Chunk-local completeness checks need boundary awareness. The range begins after `COMPUTE_USER_DATA_0..2` and ends before the rest of `SPI_RESOURCE_RESERVE_CU_6`, so register-family coverage is intentionally partial.
- `L`-suffixed masks near or above bit 31 should be handled carefully by tooling that parses constants outside the C compiler, especially on hosts where `long` width or signed interpretation differs.

## Unresolved Cross-Chunk References

- Earlier chunks contain the include guard, header license, preceding address blocks, and the start of the compute-user-data sequence through `COMPUTE_USER_DATA_2`.
- Later chunks contain the remainder of `SPI_RESOURCE_RESERVE_CU_6`, subsequent SPI registers, later address blocks, and the closing include guard.
- Address offsets for these fields are not in this chunk; they must be resolved through `gc_10_1_0_offset.h`.
- The driver routines that actually program CP rings, HQDs, interrupts, doorbells, UTCL1 controls, DMA watchpoints, and SPI debug registers are outside this source range.
- The authoritative generator or register database that explains field legality, reset values, and programming order is not visible here.
