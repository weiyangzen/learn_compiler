# Chunk Research: chunk_ad46235e14bd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h`
Line range: 5213-7810

## Scope

This chunk is a generated AMD SDMA 4.4.0 register bitfield header segment. It contains preprocessor constants only: hardware register fields are exposed as `__SHIFT` and `__MASK` macros. There are no C functions, structs, enums, executable statements, or local data objects in this range.

The range starts in the middle of the `SDMA1_RLC5_MIDCMD_CNTL` register definition, includes complete `SDMA1_RLC6` and `SDMA1_RLC7` queue blocks, then begins the `// addressBlock: sdma0_sdma2dec` block for the SDMA2 engine. Most of the chunk covers SDMA2 global engine control/status/translation/performance fields plus complete SDMA2 GFX, PAGE, and RLC0-RLC4 queue blocks. It ends inside `SDMA2_RLC5_RB_CNTL`, before that register's final `RB_VMID_MASK` and all subsequent RLC5 queue registers.

## APIs Defined In This Chunk

The API surface is the generated macro namespace consumed by AMDGPU and AMDKFD register programming code:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

These constants are intended to be paired with register address macros from companion `*_d.h` or offset headers, plus helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32`, `RREG32`, `SOC15_REG_OFFSET`, and SDMA IP-specific register access wrappers outside this file.

### SDMA1 Queue Tail

Lines 5213-5216 finish only the mask half of `SDMA1_RLC5_MIDCMD_CNTL`: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`. The corresponding shifts and register comment are immediately before this chunk.

Lines 5217-5604 define complete RLC queue field surfaces for `SDMA1_RLC6` and `SDMA1_RLC7`. Each queue block includes:

- Ring buffer control and pointer registers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer programming fields: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue execution/control fields: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, `DUMMY_REG`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, and `MIDCMD_CNTL`.

### SDMA2 Global Engine Block

Lines 5607-6430 begin `// addressBlock: sdma0_sdma2dec` and define SDMA2-wide public, control, status, address translation, performance, and diagnostic fields:

- Firmware/public register access: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VF_ENABLE`, `SDMA2_PUB_REG_TYPE0`, and `SDMA2_CONTEXT_GROUP_BOUNDARY`.
- Power and clock controls: `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_POWER_CNTL_IDLE`, `SDMA2_ULV_CNTL`, and `SDMA2_CLK_STATUS`.
- Main engine control and tuning: `SDMA2_CNTL`, `SDMA2_CHICKEN_BITS`, `SDMA2_CHICKEN_BITS_2`, `SDMA2_GB_ADDR_CONFIG`, `SDMA2_GB_ADDR_CONFIG_READ`, `SDMA2_RD_BURST_CNTL`, `SDMA2_HBM_PAGE_CONFIG`, `SDMA2_BA_THRESHOLD`, `SDMA2_RELAX_ORDERING_LUT`, `SDMA2_CRD_CNTL`, and `SDMA2_CE_CTRL`.
- Fetch/program/status surfaces: `SDMA2_RB_RPTR_FETCH_HI`, `SDMA2_RB_RPTR_FETCH`, `SDMA2_IB_OFFSET_FETCH`, `SDMA2_PROGRAM`, `SDMA2_STATUS_REG`, `SDMA2_STATUS1_REG`, `SDMA2_STATUS2_REG`, `SDMA2_STATUS3_REG`, and `SDMA2_STATUS4_REG`.
- Firmware/debug stepping and identity: `SDMA2_UCODE_CHECKSUM`, `SDMA2_F32_CNTL`, `SDMA2_FREEZE`, `SDMA2_PHASE0_QUANTUM`, `SDMA2_PHASE1_QUANTUM`, `SDMA2_PHASE2_QUANTUM`, `SDMA2_ID`, `SDMA2_VERSION`, and `SDMA2_F32_COUNTER`.
- Error detection, atomics, and RAS: `CC_SDMA2_EDC_CONFIG`, `SDMA2_EDC_COUNTER`, `SDMA2_EDC_COUNTER2`, `SDMA2_ERROR_LOG`, `SDMA2_ATOMIC_CNTL`, `SDMA2_ATOMIC_PREOP_LO`, `SDMA2_ATOMIC_PREOP_HI`, and `SDMA2_RAS_STATUS`.
- UTCL1 translation/cache/fault fields: `SDMA2_UTCL1_CNTL`, `SDMA2_UTCL1_WATERMK`, `SDMA2_UTCL1_RD_STATUS`, `SDMA2_UTCL1_WR_STATUS`, `SDMA2_UTCL1_INV0`, `SDMA2_UTCL1_INV1`, `SDMA2_UTCL1_INV2`, `SDMA2_UTCL1_RD_XNACK0`, `SDMA2_UTCL1_RD_XNACK1`, `SDMA2_UTCL1_WR_XNACK0`, `SDMA2_UTCL1_WR_XNACK1`, `SDMA2_UTCL1_TIMEOUT`, and `SDMA2_UTCL1_PAGE`.
- Address/error scratch and performance monitoring: `SDMA2_PHYSICAL_ADDR_LO`, `SDMA2_PHYSICAL_ADDR_HI`, `SDMA2_EA_DBIT_ADDR_DATA`, `SDMA2_EA_DBIT_ADDR_INDEX`, `SDMA2_SCRATCH_RAM_DATA`, `SDMA2_SCRATCH_RAM_ADDR`, `SDMA2_PERFCNT_PERFCOUNTER0_CFG`, `SDMA2_PERFCNT_PERFCOUNTER1_CFG`, `SDMA2_PERFCNT_PERFCOUNTER_RSLT_CNTL`, `SDMA2_PERFCNT_MISC_CNTL`, `SDMA2_PERFCNT_PERFCOUNTER_LO`, and `SDMA2_PERFCNT_PERFCOUNTER_HI`.
- Dummy/register typing placeholders: `SDMA2_PUB_DUMMY_REG0` through `SDMA2_PUB_DUMMY_REG3` and `SDMA2_PUB_REG_TYPE0`.

### SDMA2 Queue Blocks

Lines 6432-7794 define complete queue field surfaces for `SDMA2_GFX`, `SDMA2_PAGE`, and `SDMA2_RLC0` through `SDMA2_RLC4`. These blocks repeat the same core structure as the SDMA1 RLC queues:

- Ring buffer setup, pointer tracking, pointer writeback, and pointer polling fields.
- Indirect-buffer enable, swap, VMID, base, size, and offset fields.
- Queue status, doorbell, doorbell log, watermark, doorbell offset, and CSA address fields.
- Preemption, AQL packet control, minor pointer update, and mid-command save/restore fields.

`SDMA2_GFX` has one extra `SDMA2_GFX_CONTEXT_CNTL__RESUME_CTX` field that is not present in the PAGE or RLC queue blocks in this chunk.

Lines 7795-7810 begin `SDMA2_RLC5_RB_CNTL` and include all shifts plus masks through `RB_PRIV_MASK`. The final `RB_VMID_MASK` and the rest of the RLC5 queue block are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of this header only makes constants available to C translation units.

The implied driver control flow is external:

- Initialization and resume paths program SDMA2 global control, clock, power, golden/tuning, and queue registers using these field masks.
- Queue setup paths pack ring and indirect-buffer base addresses, pointer writeback addresses, VMIDs, privilege bits, AQL settings, and doorbell offsets.
- Runtime interrupt, hang detection, reset, preemption, RAS, debug, and virtualization paths read status/error registers and decode fields with these masks.
- Translation/cache maintenance paths use UTCL1 invalidation, XNACK, page, physical address, timeout, and watermark fields.

## State And Data Effects

This chunk does not mutate software or hardware state directly. It defines numeric constants that describe bit positions in memory-mapped SDMA registers.

The hardware state represented here includes:

- SDMA2 engine enablement, trap/interrupt policy, UTC L1 behavior, semaphore wait handling, data/fence swap policy, mid-command preemption, page interrupt behavior, auto context switching, frozen/IB-preempt interrupt behavior, and client/channel selection.
- Power and clock state such as power-gating requests/status, memory power modes, clock delays, soft override bits, idle counters, and ULV controls.
- Ring buffer and indirect-buffer state for SDMA1 RLC6/RLC7 plus SDMA2 GFX/PAGE/RLC0-RLC5, including base addresses, read/write pointer offsets, writeback memory addresses, polling configuration, VMID, privilege, endian/swap behavior, and IB size/offset.
- Queue execution and scheduler state: selected/idle/expired/exception, context-switch ability/readiness, preempted/preempt-disable, write-pointer update failures, watermarks, skip counts, context save area addresses, AQL packet metadata, minor pointer update enablement, and mid-command data snapshots.
- Translation/cache/fault state in UTCL1, including redo behavior, request/response watermarks, invalidation vectors, page attributes, read/write XNACK addresses and VMIDs, retry/fault indicators, and timeout diagnostics.
- Error, RAS, and performance state, including EDC counters, atomic pre-operation data, physical address validity, double-bit error address selection, perfcounter configuration/results, RAS SRAM/ECC state, firmware checksum, and F32 debug stepping.

## Dependencies

This file segment depends on the broader generated AMD register header set:

- Register address macros are not defined here. Consumers need the matching SDMA 4.4.0 register offset/address headers, such as the paired `sdma_4_4_0_d.h`-style definitions in the same generated family.
- Engine instance address translation is outside this header. In this tree, SDMA2 register base handling appears in SDMA-related initialization and access code such as `amdgpu/sdma_v4_4.c` and register init files that populate `adev->reg_offset[SDMA2_HWIP]`.
- Call sites normally use AMDGPU register helper macros to apply these shifts and masks rather than open-coding shifts.
- Similar macro names exist in other generated SDMA headers for different IP versions or packaging layouts, including `sdma2/sdma2_4_2_2_sh_mask.h` and GC-combined headers. The active ASIC/IP version must select the matching generated header because field layouts can differ.

No Linux kernel functions, types, locks, or module symbols are introduced by this chunk itself.

## Risks And Invariants

- The chunk boundaries split register definitions. `SDMA1_RLC5_MIDCMD_CNTL` begins before line 5213, and `SDMA2_RLC5_RB_CNTL` continues after line 7810. Any merged report or generated documentation must stitch those definitions across chunks.
- Shift/mask pairs are hardware ABI data. A wrong bit constant can program unrelated fields and cause DMA queue hangs, incorrect VMID/privilege selection, missed interrupts, interrupt storms, bad pointer writeback, memory faults, RAS misreporting, or data corruption.
- Repeated queue blocks are intentionally repetitive. Mechanical deduplication would be risky because queue-specific differences exist, such as the `SDMA2_GFX_CONTEXT_CNTL__RESUME_CTX` field and the split/partial boundary blocks.
- Address fields encode alignment in their low bits. Several low address fields start at bit 2, `IB_BASE_LO` fields start at bit 5, and high address masks vary between full-width and reduced-width forms. Callers must preserve those alignment contracts.
- VMID and privilege fields in `RB_CNTL` and `IB_CNTL` are security-sensitive for GPU virtual memory isolation and virtualization.
- Doorbell, write-pointer polling, and read-pointer writeback fields must be coherent with queue memory allocation, CPU-visible writeback buffers, and endian/swap settings.
- UTCL1 invalidation and XNACK fields affect GPUVM correctness. Misdecoding or misprogramming them can invalidate the wrong VMID/range or hide real page faults.
- Power/clock and relaxed-ordering controls are ordering- and timing-sensitive. Incorrect use can create subtle failures even when queue programming appears valid.
- Some registers expose broad `RESERVED`, `DUMMY`, or whole-word `DATA` fields. These should not be treated as permission to alter reserved hardware bits outside known programming sequences.
- Numeric masks use an `L` suffix and represent 32-bit register fields. Consumers should continue using normal kernel unsigned register helpers to avoid width/sign surprises.

## Unresolved Cross-Chunk References

- `SDMA1_RLC5_MIDCMD_CNTL__DATA_VALID__SHIFT`, `COPY_MODE__SHIFT`, `SPLIT_STATE__SHIFT`, and `ALLOW_PREEMPT__SHIFT` are immediately before this chunk at lines 5209-5212.
- `SDMA2_RLC5_RB_CNTL__RB_VMID_MASK` is immediately after this chunk at line 7811, followed by the rest of the `SDMA2_RLC5` queue block.
- Earlier SDMA0 and SDMA1 register blocks, including the start of `SDMA1_RLC5`, are outside this range and are needed to understand the full SDMA 4.4.0 header structure.
- Later SDMA2 RLC5-RLC7 queue definitions, header epilogue, and any remaining generated macros are outside this range.
- Register address definitions, instance maps, reset values, access permissions, and the generator/database that produced these masks are not present in this chunk.
- Actual programming sequences, synchronization, polling loops, reset ordering, interrupt routing, and hang recovery behavior live in AMDGPU/AMDKFD source files that include this header.
