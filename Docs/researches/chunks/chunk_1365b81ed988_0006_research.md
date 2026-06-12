# Chunk Research: chunk_1365b81ed988_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 12498-15126

## Scope

This chunk is a generated AMD GC 12.1.0 register field header section. It contains preprocessor constants for bit shifts and masks, not executable C logic. Consumers include this file to build, decode, or preserve fields in GPU command-processor, queue, graphics-pipeline, cache/GCR, DMA, scratch, performance-counter, and MES registers.

The range starts in the middle of the `CP_GFX_HQD_IQ_TIMER` field definitions and ends at the first `CP_MES_MCYCLE_LO__CYCLE_LO__SHIFT` macro, before that register's mask. Within the requested range there are roughly 483 register comment blocks, 1062 `__SHIFT` macros, and 1081 `_MASK` macros.

## APIs And Register Groups

The public API in this chunk is a flat macro namespace:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the field mask as a 32-bit hexadecimal constant with an `L` suffix.
- Register comment lines, such as `//CP_HQD_PQ_CONTROL`, delimit groups but do not define symbols.

The chunk begins with continued graphics HQD queue macros from the previous address block:

- `CP_GFX_HQD_*` queue status/control and MQD fields.
- Four `CP_DMA_WATCHn_*` watchpoint definitions, plus `CP_DMA_WATCH_STAT*`.
- Jump-table status, CP busy hysteresis, FED error-address, ring-buffer status, RCIU CAM data, timestamp offset, SDMA command-stream status, UTCL1 status, soft reset, and CPC graphics control fields.

It then defines multiple explicit address blocks:

- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cpphqddec` at lines 12908-13468: compute HQD/HPD queue state, MQD base, queue VMID, persistent state, priorities, quantum, packet queue and indirect-buffer pointers, doorbells, dequeue/offload/message state, scheduler/status/control registers, EOP rings, context-save state, GDS resources, HQD errors, AQL dispatch IDs, DDID counters, and kernel-dispatch base/control.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gfxdec0` at lines 13469-13641: graphics context and draw-state fields including coherent destination bases, pipe/ring/VMID, VGT draw/DMA/index/event/tessellation fields, shader stage enables, transform feedback, tessellation distribution, and LS/HS config.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvf_cpdec` at lines 13642-13913: PF/VF-visible command-processor control fields, especially MEC/ME reset/halt/step/cache invalidation controls and `CP_UNMAPPED_QUEUE0` through `CP_UNMAPPED_QUEUE63`, doorbell, and queue-bank hit masks.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvf_grbmdec` at lines 13914-13930: GRBM graphics control and nowhere register fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_cpdec` at lines 13931-14019: PF-only CP fetcher/DFY controls, status, address, sixteen data registers, and command size fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_cpphqddec` at lines 14020-14063: PF-only HPD/MES ROQ offsets and HPD status.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfonly_gcrdec` at lines 14064-14178: GCR general controls, target disable/status bits, command status, TLB shootdown fields, and spare/credit fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_gfxudec` at lines 14179-14998: user-config CP/VGT/PA/SC counters, scratch registers and atomics, append/fence/preop registers, CP ME/PFP DMA controls and addresses, indirect buffer and command buffer base/size fields, EOP done controls, DB buffer fields, coherency controls, RLC GPM perf counters, GRBM index, and GE/VGT draw primitive fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cprs64dec` at lines 14999-15126: start of MES RISC-style control/status registers, including program counter and interrupt vector starts, MES pipe control, pipe priorities, interrupt enable/pending fields, scratch index/data, instruction pointer, and machine-status/exception-address/cause registers.

## Control Flow

There is no runtime control flow in this header slice. The only ordering is generated declaration order:

1. A register comment names the active register.
2. One or more `__SHIFT` macros define field positions.
3. Matching `_MASK` macros define the bit masks for those fields.
4. Address-block comments reset the hardware-register namespace context for subsequent register groups.

Driver code elsewhere supplies the control flow by using these constants in read/modify/write paths, register dumps, queue setup, command submission, interrupt/error handling, preemption, debug, and reset sequences.

## State Model

The macros describe hardware state rather than mutating software state directly.

Important state represented in this chunk includes:

- Queue lifecycle: `ACTIVE`, `BUSY_GATE`, `QUEUE_IDLE`, `DEQUEUE_REQ`, suspend/dequeue pending bits, scheduler type, run-once/static queue flags, MES interrupt pipe selection, and concurrent process counts.
- Queue addressing and pointers: PQ/IB/EOP/context-save/KD base addresses, high address fields, read/write pointers, poll/report addresses, DDID read/write pointers, and dispatch ID counters.
- Memory and privilege attributes: VMID, IB VMID, VQID, TMZ, cache policy, scope, privilege state, KMD queue, EXE disable, and queue/message/offload processing flags.
- Error/status reporting: HQD UTCL1 source errors, AQL/SUA/EDC errors, watchpoint hit/stat fields, CP DMA translation error VMID/type fields, HPD and GCR status fields, sample/pipeline active bits, and coherency completion state.
- Engine control: ME/MEC/MES invalidation, reset, halt, step, pipe enable/disable, DFY enable/mode/LFSR controls, CP soft reset bits, and GCR command/status fields.
- Graphics draw state: VGT DMA base/size/index type, draw initiator, event initiator/address, shader stage enables, tessellation factors/distribution, transform feedback fields, primitive/index/instance counts, primitive ID reset, GE throttling, stereo, VRS rate, and GS fast-launch dimensions.
- Counters and scratch: VGT/PA/SC invocation and primitive counters, RLC GPM perf counters, CP scratch data/index and atomic scratch registers, append/fence registers, and MES machine counter/status placeholders.

## Dependencies

This chunk depends on generated-register-header conventions used throughout AMDGPU:

- Inclusion from an address header or driver source that knows the corresponding register offsets. This file provides masks and shifts only; it does not provide register addresses.
- Common AMDGPU bitfield helpers or open-coded expressions that combine masks and shifts, such as setting a value by shifting then masking, or extracting a field by masking then shifting.
- Hardware naming and semantics from the GC 12.1.0 register database. The header does not document enum values for multi-bit fields such as priority, cache policy, scope, interrupt type, queue size, or scheduler type.
- Neighboring chunks for complete register groups that are cut by this line range.

Major external consumers are expected to be CP/MES/HQD queue management, gfx ring setup, KFD compute queue setup, reset/debug code, register dump tooling, and low-level command processor DMA/coherency paths in the AMD DRM driver.

## Risks And Edge Cases

- The chunk starts mid-register: `CP_GFX_HQD_IQ_TIMER` has earlier field shifts outside this range. A merged report must combine with the previous chunk to avoid presenting an incomplete register.
- The chunk ends mid-register: `CP_MES_MCYCLE_LO__CYCLE_LO__SHIFT` appears here, but `CP_MES_MCYCLE_LO__CYCLE_LO_MASK` is in the following lines. Any per-file summary must reconcile this split.
- Many macros are mechanically similar but not interchangeable. For example, `CP_DMA_ME_SRC_ADDR_HI` includes translation-error fields while `CP_DMA_PFP_SRC_ADDR_HI` in this chunk exposes only address bits.
- Address alignment is encoded in masks and shifts. Several low-address fields start at bit 2, 3, 5, 8, or 12; callers must not treat all base-address fields as raw unshifted full 32-bit values.
- Some names expose generated spelling quirks, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE`. Consumers must use the exact macro spelling.
- Multi-bit fields lack local enum definitions. Incorrect literal values can compile cleanly while programming invalid queue priority, cache policy, scope, DMA selector, shader-stage, tessellation, or GCR command values.
- Status and control fields share some registers, especially GCR, HQD, ME/MEC/MES, and DMA registers. Read-modify-write code must preserve unrelated status/reserved bits where required by hardware.
- PF-only and PF/VF-visible blocks are adjacent. Code that runs in virtual-function contexts must not assume all similarly named CP/HQD/GCR fields are accessible.
- Full-width `0xFFFFFFFFL` masks are common; using signed `long` assumptions or narrower temporary types in consumers can produce portability or warning issues on nonstandard build configurations.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `CP_GFX_HQD_IQ_TIMER` and for the address-block context before line 12498.
- The following chunk is needed for the rest of `CP_MES_MCYCLE_LO` and subsequent MES counter/identity registers.
- Register offset definitions are not in this `_sh_mask.h` chunk; they should be resolved from the matching GC 12.1.0 offset/address header.
- Enum meanings for fields such as priority, scope, cache policy, queue size, doorbell mode/source, interrupt type, GCR source/control, DMA source/destination selectors, and shader/tessellation mode are outside this chunk.
- Actual read/write sequencing, locking, reset ordering, and privilege checks are implemented by AMDGPU/KFD driver code outside this generated header.
