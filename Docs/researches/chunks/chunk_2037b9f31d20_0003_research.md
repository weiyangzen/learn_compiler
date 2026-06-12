# Chunk Research: chunk_2037b9f31d20_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 5198-7638

## Scope

This chunk is part of a generated AMD GC 10.1.0 register field header. It contains only C preprocessor constants: field `__SHIFT` values and field `_MASK` values for hardware registers. There are no functions, structs, enums, includes, or executable statements in this range.

The range contains about 2,170 `#define` exports, split almost evenly between shift and mask constants. The visible register groups are:

- Tail of the SDMA1 RLC6/RLC7 queue context area, continuing from a prior chunk.
- `gc_grbmdec` global graphics register bus manager fields.
- `gc_cpdec` command processor fields.
- Start and most of the visible `gc_padec` primitive assembler/scan-converter/front-end geometry fields, ending mid-register.

## API Surface

The public API is the macro namespace itself. Consumers include this header and combine these constants with register address macros from `gc_10_1_0_offset.h`, default values from `gc_10_1_0_default.h`, and AMDGPU bitfield helpers or manual masking/shifting.

Main exported families in this chunk:

- `SDMA1_RLC6_*` and `SDMA1_RLC7_*`: ring buffer, indirect buffer, write-pointer polling, read-pointer writeback, context status, doorbell, CSA address, AQL, preemption, watermark, dummy, and mid-command data/control fields. These describe queue context state for SDMA instance 1 RLC queues 6 and 7.
- `GRBM_*`: global graphics status, per-SE status, power control, clock gating, wait-idle, soft reset, read/write/IOV error capture, trap registers, scratch registers, GFX selection/control, IH credit, UTCL2 invalidation ranges, fence ranges, and nowhere register fields.
- `CP_*`: command processor CPC/CPF/MEC/ME/PFP/CE status, busy, stalled, free-count, halt, compare/count, instruction pointer, context, preemption, ring pointer, write-pointer polling, queue threshold, queue availability, command index/data, ROQ/STQ/MEQ/CEQ queue statistics.
- `VGT_*`, `WD_*`, `GE_*`, `IA_UTCL1_*`, `GFX_PIPE_CONTROL_*`, `CC_GC_*`, and `GC_USER_*`: vertex/geometry front-end FIFO depths, cache invalidation, ring sizes, UTCL1 control/status, work distributor control/QoS, primitive configuration, geometry engine control/status, shader-array configuration, and DMA primitive/control fields.
- `PA_*`: clipper, setup, scan converter, binner, PBB, primitive header, FIFO sizing, sideband delays, and enhancement/tile steering fields. These include many enable/disable bits and performance/workaround toggles.

The macro naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

## Control Flow

There is no direct runtime control flow in this chunk. Compile-time flow is simple textual substitution by the C preprocessor.

Runtime behavior is indirect: AMDGPU/KFD code reads or writes hardware registers and uses these macros to extract or compose field values. For example, status polling code can test `GRBM_STATUS2__EA_BUSY_MASK`, and queue setup code can write SDMA, CP, or PA fields by shifting a value by `__SHIFT` and masking with `_MASK`.

The chunk order follows hardware address blocks, not program logic:

- Lines 5198-5519 continue SDMA1 RLC queue definitions.
- Lines 5521-5997 cover `gc_grbmdec`.
- Lines 5999-6834 cover `gc_cpdec`.
- Lines 6836-7638 cover the beginning of `gc_padec`.

## State Model

The constants describe persistent and transient GPU hardware state, not software-owned storage.

- Queue state: SDMA ring/IB pointers, bases, sizes, doorbells, CSA addresses, AQL controls, preemption bits, and mid-command data.
- Global graphics state: GRBM busy/idleness bits, per-SE pipeline status, power and clock control, soft reset bits, trap/error capture, scratch registers, IOV error status, and invalidation/fence ranges.
- Command processor state: CP busy/stalled/status snapshots, MEC/ME/PFP/CE counters, instruction pointers, context/preemption controls, ring pointers, ROQ/STQ/MEQ/CEQ availability and thresholds.
- Geometry/rasterization state: VGT, WD, GE, IA, PA clip/setup/scan-converter/binner/PBB FIFO sizing and control fields.

Several fields are status-only or diagnostic by naming, while others are controls or workaround toggles. The header itself does not encode access permissions, reset ordering, polling timeouts, side effects, or whether a field is read-only/write-only.

## Dependencies

Direct textual dependencies are minimal because this header only defines macros. Practical dependencies visible from nearby files and usage:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h` supplies `mm*` register addresses and base indexes for the same GC 10.1.0 blocks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h` supplies reset/default values for many matching registers.
- Consumers include AMDGPU and KFD sources such as `gfx_v10_0.c`, `gfxhub_v2_0.c`, `sdma_v5_0.c`, `nv.c`, `mxgpu_nv.c`, `amdgpu_amdkfd_gfx_v10.c`, `kfd_mqd_manager_v10.c`, `kfd_packet_manager_v9.c`, and `kfd_device_queue_manager_v10.c`.
- Some SDMA register field names also exist in SDMA-specific generated headers, so include order and ASIC-family selection matter.

## Risks

- Because these constants map directly to hardware bit layouts, any incorrect shift or mask can produce silent register corruption, bad status decoding, broken queue setup, hangs, or missed error conditions.
- The chunk is generated-style data with no type checking. A mask from one register can be accidentally used with another register if names are manually selected incorrectly.
- Several fields are named as disables, workarounds, ECO spares, or performance/clock-gating controls. Misprogramming them may affect stability, power, or performance even when the code compiles cleanly.
- Boundary truncation is significant for chunk research: the first and last register groups are incomplete in this slice, so a merged report must not infer full field coverage from this chunk alone.
- The header does not document register side effects, required sequencing, ASIC revision exceptions, or security/virtualization constraints. Those semantics must come from driver code, generated register specs, or surrounding chunks.

## Unresolved Cross-Chunk References

- The chunk begins after the `//SDMA1_RLC6_IB_CNTL` comment and after its `__SHIFT` definitions. Lines before 5198 define `SDMA1_RLC6_IB_CNTL__IB_ENABLE__SHIFT`, `IB_SWAP_ENABLE__SHIFT`, `SWITCH_INSIDE_IB__SHIFT`, and `CMD_VMID__SHIFT`; this chunk only contains the matching masks.
- The SDMA1 RLC6 block itself started earlier, so register address block context and preceding RLC6 RB fields are in a prior chunk.
- The chunk ends before `PA_SC_TILE_STEERING_CREST_OVERRIDE__SA_SELECT_MASK` and `PA_SC_TILE_STEERING_CREST_OVERRIDE__FORCE_TILE_STEERING_OVERRIDE_USE_MASK`, which appear immediately after line 7638.
- The next address block, `gc_sqdec`, begins after the completed tile-steering override register and is outside this chunk.
- Whole-file synthesis should reconcile this chunk with earlier/later chunks to avoid splitting SDMA, PA tile steering, and address-block summaries at artificial line boundaries.
