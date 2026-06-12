# Chunk Research: chunk_97820fe5b241_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`  
Line range: 1-2530

## Scope And Role

This chunk is the first 2,530 lines of the generated AMD SDMA 4.4.2 shift/mask header. It contains the MIT-style license, include guard `_sdma_4_4_2_SH_MASK_HEADER`, and 2,138 `#define` constants describing bit positions and masks for SDMA MMIO register fields in the `aid_sdma_insts_sdma0_sdmadec` address block.

The file does not define executable C functions or data objects. Its API surface is preprocessor symbols consumed by SDMA driver code through field helper macros such as `REG_SET_FIELD()` and direct bit tests. The adjacent `sdma_4_4_2_offset.h` header supplies register addresses; this header supplies the per-register field layout.

The requested range ends inside the `SDMA_RLC4_*` register family, after the `SDMA_RLC4_RB_CNTL` field masks and before the rest of the RLC4 queue register field definitions.

## Macro API Surface

The public interface in this chunk is a set of macro pairs using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups covered in this chunk:

- Global SDMA microcode and control registers: `SDMA_UCODE_ADDR`, `SDMA_UCODE_DATA`, `SDMA_F32_CNTL`, `SDMA_PROGRAM`, `SDMA_STATUS_REG`, `SDMA_STATUS1_REG`, `SDMA_STATUS2_REG`, `SDMA_STATUS3_REG`, `SDMA_STATUS4_REG`, `SDMA_CNTL`, `SDMA_POWER_CNTL`, `SDMA_CLK_CTRL`, `SDMA_FREEZE`, `SDMA_POWER_GATING`, `SDMA_PGFSM_*`, and related clock/power/status controls.
- Virtualization and VM registers: `SDMA_MMHUB_CNTL`, `SDMA_MMHUB_TRUSTLVL`, `SDMA_VM_CNTL`, `SDMA_VM_CTX_LO`, `SDMA_VM_CTX_HI`, `SDMA_ACTIVE_FCN_ID`, `SDMA_VM_CTX_CNTL`, `SDMA_VIRT_RESET_REQ`, `SDMA_VF_ENABLE`, and GPU IOV violation logs.
- Register classification bitmaps: `SDMA_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA_PUB_REG_TYPE0` through `TYPE3`, which expose one-bit membership flags for context/public register save/restore groups.
- Error detection, RAS, EDC, and error log registers: `CC_SDMA_EDC_CONFIG`, `SDMA_EDC_COUNTER`, `SDMA_EDC_COUNTER2`, `SDMA_RAS_STATUS`, `SDMA_UE_ERR_STATUS_LO`, `SDMA_UE_ERR_STATUS_HI`, `SDMA_ERROR_LOG`, and related address/data registers.
- UTCL1 translation/cache controls and status: `SDMA_UTCL1_CNTL`, watermarks, read/write status banks, invalidation/XNACK registers, timeout, and page controls.
- Performance counter registers: `SDMA_PERFCNT_PERFCOUNTER0_CFG`, `SDMA_PERFCNT_PERFCOUNTER1_CFG`, result control, miscellaneous control, and low/high counter result fields.
- Addressing and configuration registers: `SDMA_GB_ADDR_CONFIG`, `SDMA_GB_ADDR_CONFIG_READ`, `SDMA_PHYSICAL_ADDR_LO`, `SDMA_PHYSICAL_ADDR_HI`, HBM page config, burst controls, and SDMA ID/version fields.
- Ring/context queue families for `SDMA_GFX_*`, `SDMA_PAGE_*`, and `SDMA_RLC0_*` through `SDMA_RLC3_*`, plus the beginning of `SDMA_RLC4_*`.

The ring/context queue families repeat a common field layout for:

- Ring buffer control, base, read pointer, write pointer, and write-pointer polling registers.
- Indirect buffer control, read pointer, offset, base, and size registers.
- Skip count, context status, doorbell, doorbell log, watermark, CSA address, preempt, dummy, AQL, minor pointer update, mid-command data, and mid-command control registers.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled only by the preprocessor include guard.

Runtime behavior emerges in consumers. For example, `amdgpu/sdma_v4_4_2.c` reads and writes SDMA registers such as `regSDMA_GFX_RB_CNTL`, then uses these macros through `REG_SET_FIELD()` to set fields including `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `IB_ENABLE`, `DOORBELL.ENABLE`, `DOORBELL_OFFSET.OFFSET`, and `UTC_L1_ENABLE`. `amdgpu_amdkfd_gc_9_4_3.c` uses the RLC queue masks directly when loading KFD SDMA MQDs, including disabling `SDMA_RLC0_RB_CNTL__RB_ENABLE_MASK` and polling `SDMA_RLC0_CONTEXT_STATUS__IDLE_MASK`.

## State And Data Semantics

The chunk encodes hardware register state, not software-owned state. Important state categories visible here include:

- Engine control state: halt, step, reset, auto context switch, soft reset, SEM wait, freeze, idle detection, clock gating, power gating, and firmware control bits.
- Queue state: ring enablement, ring size, ring base addresses, read/write pointers, writeback and polling addresses, doorbell enable/capture state, queue VMID/privilege, indirect buffer state, AQL packet sizing, and minor pointer update enablement.
- Context-switch state: context selected/idle/expired/exception flags, context switch readiness, preempted/preempt disable flags, CSA address fields, mid-command split/copy/preempt state, and register type bitmaps used for context save/restore classification.
- VM and virtualization state: active VF ID, PF/VF reset requests, VF enablement, VM context address/control fields, MMHUB unit/trust level fields, and GPU IOV violation logs.
- Translation/cache state: UTCL1 redirection, ordering, client ID, invalidation, XNACK, timeout, page, and read/write outstanding status fields.
- Diagnostics and reliability state: status registers, EDC counters, UE error status, RAS status, error log fields, performance counter selection/result fields, and miscellaneous dummy/scratch registers.

Most address fields expose alignment constraints through nonzero shifts and low-bit-cleared masks, such as `ADDR` fields starting at bit 2 or bit 5. Full-width data/pointer fields generally use `0xFFFFFFFFL`, while high address fields may be narrower, such as 24-bit high base addresses.

## Dependencies

Direct consumers must include this header together with `sdma_4_4_2_offset.h`, because the offset header defines symbols such as `regSDMA_GFX_RB_CNTL` while this header defines symbols such as `SDMA_GFX_RB_CNTL__RB_ENABLE_MASK` and `SDMA_GFX_RB_CNTL__RB_ENABLE__SHIFT`.

Known local consumers visible from this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4_2.c`, which programs SDMA firmware, rings, page queues, doorbells, context switching, power/control registers, and debug register lists.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, which programs and inspects SDMA RLC queue registers for KFD/HQD SDMA queue management.

The macros rely on AMDGPU/SOC15 register helper conventions, especially generated register names, instance-aware accessors such as `RREG32_SDMA()`/`WREG32_SDMA()`, SOC15 offset calculations, and bitfield helper macros that concatenate register and field names.

## Risks And Maintenance Notes

This is generated hardware contract data. Manual edits are high risk because a single wrong shift or mask silently corrupts MMIO programming and may break ring setup, queue scheduling, VM fault handling, reset, power management, or diagnostics.

Many queue families intentionally duplicate the same field names across `GFX`, `PAGE`, and `RLCn` prefixes. Consumers depend on the exact prefix matching the register being programmed. Accidentally using a mask from a different family may compile if the field names are similar, but it documents the wrong hardware block and may become incorrect if future ASIC definitions diverge.

Masks use the `L` suffix and are intended for 32-bit register fields. Callers should keep the usual unsigned 32-bit MMIO typing discipline to avoid sign-extension or width surprises when composing wider address values.

Several fields encode alignment by excluding low bits. Consumers that write raw register values instead of using helper macros must preserve those alignment requirements, for example doorbell offsets and ring pointer writeback addresses with masks ending in `...FFFC`, and IB base low addresses with masks ending in `...FFE0`.

Register type bitmap macros have broad `RESERVED` masks. Driver code should avoid treating reserved bits as writable feature flags unless validated against the hardware specification or generated source.

Because this header is paired with offset headers and packet/firmware logic, validating it in isolation is limited. Build-time success only proves symbols exist; behavioral validation requires hardware-facing SDMA initialization, reset, queue, and KFD queue-load paths.

## Unresolved Cross-Chunk References

The full header continues after line 2530. The immediate continuation completes `SDMA_RLC4_*` definitions starting with `SDMA_RLC4_RB_BASE`, `RB_RPTR`, write-pointer polling, IB, context status, doorbell, status, watermark, CSA, AQL, minor pointer update, and mid-command fields.

Later lines also define additional RLC queue families beyond the partial `RLC4` section visible here. The merged per-file report should describe the complete number of RLC queue families only after reviewing the remainder of the file.

The include guard opened in this chunk is not closed by line 2530; the closing `#endif` is outside the requested range.

The precise generation source for this header is not visible in this chunk. Any cross-check of mask correctness must consult the ASIC register generator inputs or AMD hardware specification, not just nearby C consumers.
