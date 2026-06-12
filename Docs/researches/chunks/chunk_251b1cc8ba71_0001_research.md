# Chunk Research: chunk_251b1cc8ba71_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_sh_mask.h`
Line range: 1-2560

## Scope

This chunk is the first slice of the generated SDMA0 4.2.2 register shift/mask header for the `sdma0_sdma0dec` address block. It contains C preprocessor constants only: header guard setup, register-group comments, and `#define` symbols for register field bit shifts and masks.

There are no C functions, structs, storage objects, runtime branches, or direct MMIO reads/writes in this range. The visible API surface is the generated macro namespace consumed by AMDGPU register helpers and direct bit tests. The requested range contains 2,127 `#define` lines and ends before the file's closing `#endif`; the full source file continues through line 3002.

## APIs And Register Blocks

The macros follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. They describe bit layout only; absolute register addresses are supplied by the matching `sdma0_4_2_2_offset.h` header.

Lines 26-58 define base SDMA0 public fields for microcode access, VM context programming, active function/VF state, virtual reset requests, and VF enable state:

- `SDMA0_UCODE_ADDR` and `SDMA0_UCODE_DATA` expose microcode address/data windows.
- `SDMA0_VM_CNTL`, `SDMA0_VM_CTX_LO`, `SDMA0_VM_CTX_HI`, and `SDMA0_VM_CTX_CNTL` expose VM command, context address, privilege, and VMID fields.
- `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, and `SDMA0_VF_ENABLE` describe SR-IOV/PF/VF-facing control and status bits.

Lines 61-156 define context-register type bitmaps. `SDMA0_CONTEXT_REG_TYPE0` through `TYPE3` group context-save/restore membership bits for GFX ring-buffer, indirect-buffer, doorbell, status, mid-command, and reserved registers. These are not the data registers themselves; they identify which context registers belong to each generated type group.

Lines 159-352 define public-register type bitmaps. `SDMA0_PUB_REG_TYPE0` through `TYPE3` map many public SDMA0 registers into generated bitmap fields, including ucode, VM, public status/configuration, UTCL1, power, performance, IOV violation, and DBIT address registers. These fields can be used by firmware or driver logic to classify public registers by type.

Lines 353-1117 define detailed public SDMA0 register fields:

- MMHUB and address/memory configuration: `SDMA0_MMHUB_CNTL`, `SDMA0_GB_ADDR_CONFIG`, `SDMA0_GB_ADDR_CONFIG_READ`, physical address split registers, and page/hole controls.
- Power and clock control: `SDMA0_POWER_CNTL`, `SDMA0_CLK_CTRL`, `SDMA_POWER_GATING`, `SDMA_PGFSM_CONFIG`, `SDMA_PGFSM_WRITE`, `SDMA_PGFSM_READ`, `SDMA0_POWER_CNTL_IDLE`, and `SDMA0_ULV_CNTL`.
- Engine control and scheduling: `SDMA0_CNTL`, `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_PHASE0_QUANTUM`, `PHASE1_QUANTUM`, `PHASE2_QUANTUM`, `SDMA0_FREEZE`, `SDMA0_F32_CNTL`, `SDMA0_F32_COUNTER`, and `SDMA0_UNBREAKABLE`.
- Fetch/program/status surfaces: `SDMA0_RB_RPTR_FETCH_HI`, `SDMA0_RB_RPTR_FETCH`, `SDMA0_IB_OFFSET_FETCH`, `SDMA0_PROGRAM`, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, and `SDMA0_STATUS3_REG`.
- Error/correction and diagnostics: `SDMA0_EDC_CONFIG`, `SDMA0_EDC_COUNTER`, `SDMA0_EDC_COUNTER_CLEAR`, `SDMA0_ERROR_LOG`, dummy registers, and performance monitor/counter registers.
- Atomic controls: `SDMA0_ATOMIC_CNTL`, `SDMA0_ATOMIC_PREOP_LO`, and `SDMA0_ATOMIC_PREOP_HI`.
- UTCL1 and VM fault/XNACK controls: `SDMA0_UTCL1_CNTL`, `WATERMK`, read/write status, invalidation registers, read/write XNACK address/vector registers, timeout limits, and page request fields.
- GPU IOV violation logging: `SDMA0_GPU_IOV_VIOLATION_LOG` and `LOG2`.
- EA DBIT address data/index registers.

Lines 1118-1307 define the GFX queue context fields. The block covers ring buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, indirect-buffer control/base/size/offset, skip count, context status, doorbell enable/capture, context resume, queue status, doorbell log, watermarks, doorbell offset, CSA address, IB sub-remaining count, preempt request, dummy register, AQL control, minor pointer update, and mid-command data/control.

Lines 1309-1495 define an equivalent PAGE queue context block. The same major field families appear under `SDMA0_PAGE_*`: RB setup, WPTR polling, RPTR writeback, IB setup, context status, doorbell/status/log/watermarks, CSA, preempt, AQL, minor pointer update, and mid-command data/control.

Lines 1497-2435 define complete repeated RLC queue context blocks for `SDMA0_RLC0` through `SDMA0_RLC4`. Each instance mirrors the PAGE/GFX queue shape: ring-buffer control and addresses, indirect-buffer controls, context status, doorbell, status/log/watermark, CSA address, preempt, AQL, minor pointer update, and mid-command state.

Lines 2437-2560 begin the `SDMA0_RLC5` queue block. The visible part runs from `SDMA0_RLC5_RB_CNTL` through `SDMA0_RLC5_CSA_ADDR_LO`; the high CSA address and the rest of RLC5 continue after this chunk.

## Control Flow

This chunk has no executable control flow. Runtime behavior comes from consumers that combine these masks/shifts with offset macros and MMIO helpers.

A concrete consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, which includes this header with `sdma0_4_2_2_offset.h`. In that code, queue management computes an SDMA engine base and RLC queue stride from `mmSDMA0_RLC*` offsets, disables `RB_ENABLE`, polls `SDMA0_RLC0_CONTEXT_STATUS__IDLE_MASK`, writes doorbell/RB/IB/CSA-related registers, toggles `SDMA0_RLC0_MINOR_PTR_UPDATE`, and re-enables the ring using `REG_SET_FIELD` and direct mask operations.

The hardware flows represented by field names include:

- Microcode load/checksum and F32 halt/step/freeze control.
- VM context programming, UTCL1 invalidation, XNACK recording, page request handling, and physical address lookup state.
- SDMA public power, clock, gating, ULV, and PGFSM transitions.
- Ring-buffer and indirect-buffer queue setup for GFX, PAGE, and RLC queues.
- Doorbell enable/capture/logging and write-pointer polling.
- Context save/restore, preemption, mid-command capture, and AQL packet handling.
- EDC counters, performance counters, IOV violation logging, and public status/error diagnostics.

Required sequencing, polling, write-one-to-clear behavior, and hardware side effects are not encoded here.

## State And Data Effects

The chunk itself defines immutable compile-time constants. The runtime state represented by the constants includes:

- Queue configuration: RB enable/size/swap/writeback timer, RB base, RPTR/WPTR, WPTR polling address/frequency, IB enable/base/size/offset, VMID, privilege, AQL packet sizing, and minor pointer update control.
- Queue status: selected/idle/expired/exception/context-switch/preempt state, doorbell capture, WPTR update pending/fail counts, watermarks, and mid-command data-valid/split/preempt fields.
- SDMA-wide configuration: global control bits, UTC L1, trap/interrupt enables, data/fence swap, auto context switch, copy efficiency, burst/read thresholds, relaxed ordering, and clock/power settings.
- VM/UTCL1 state: invalidation vectors, XNACK address/VMID/vector, page faults/null pages, redo/invack delays, FIFO empty/full indicators, page request type, and physical address validity/dirty bits.
- Diagnostics and counters: EDC source bits and clear register, performance select/enable/clear/count fields, status registers, error logs, IOV violation status/address/VFID, and dummy/spare values.

Because the macros are untyped preprocessor constants, consumers must pair each field with the correct register, SDMA engine, queue instance, and ASIC generation.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_2_2_offset.h`; it provides the `mmSDMA0_*` register offsets and base indices that make these masks addressable.
- The exact header is directly included by `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, alongside SDMA1-SDMA7 4.2.2 offset/mask headers for the other engines.
- Consumers depend on AMDGPU register helper conventions such as `REG_SET_FIELD`, `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, and direct `MASK` tests.
- The RLC queue blocks depend on a repeated register layout: Arcturus KFD code computes queue offsets using the stride between `mmSDMA0_RLC1_RB_CNTL` and `mmSDMA0_RLC0_RB_CNTL`, then applies the same `SDMA0_RLC0_*` masks to the selected queue window.
- Field correctness depends on generated ASIC register specifications. The repeated GFX/PAGE/RLC patterns and paired SDMA0-SDMA7 headers indicate this file should be regenerated from the authoritative register database rather than manually edited.

## Risks And Invariants

- The primary invariant is exact shift/mask fidelity. A wrong bit position silently programs or tests the wrong hardware bit while still compiling.
- Repeated queue blocks create copy/generation risk. GFX, PAGE, RLC0-RLC5, and later RLC6-RLC7 use near-identical fields, so an instance prefix or mask error can affect one queue family without affecting others.
- The requested chunk ends mid-block. `SDMA0_RLC5_CSA_ADDR_LO` is present, but the high CSA address and later RLC5 fields are outside this range.
- High-bit and full-width masks such as `0x80000000L` and `0xFFFFFFFFL` require width-preserving unsigned register operations. Signed arithmetic or ad hoc extraction can introduce sign-extension or truncation bugs.
- Several fields likely have hardware side effects, including reset, enable, preempt, clear, freeze, invalidate, doorbell, and performance-counter clear bits. This header cannot tell consumers whether read-modify-write is safe for those registers.
- Queue setup fields have ordering requirements visible only in consumer code. For example, disabling a ring, waiting for context idle, programming pointers/base/doorbell, and re-enabling the ring must be ordered by the queue-management code, not by these macros.
- Context/type bitmap registers and public register type registers are easy to confuse with ordinary control registers; they encode register membership/classification bits rather than configuring the named target registers directly.
- Masks for fields whose hardware name includes `MASK` or reserved fields can produce visually noisy macro names. Consumers must distinguish generated mask suffixes from semantic field names.

## Unresolved Cross-Chunk References

- The file-level closing `#endif` is outside this requested range because the source continues to line 3002.
- `SDMA0_RLC5_CSA_ADDR_HI`, `SDMA0_RLC5_IB_SUB_REMAIN`, `SDMA0_RLC5_PREEMPT`, `SDMA0_RLC5_RB_AQL_CNTL`, `SDMA0_RLC5_MINOR_PTR_UPDATE`, and `SDMA0_RLC5_MIDCMD_*` continue immediately after line 2560.
- Complete `SDMA0_RLC6` and `SDMA0_RLC7` queue blocks are after this chunk.
- Absolute register addresses and queue stride details require `sdma0_4_2_2_offset.h`.
- The runtime sequencing for Arcturus SDMA HQD load/dump/is-occupied/destroy flows is in AMDGPU/KFD source code, not in this generated mask header.
- Hardware semantics for VM invalidation, XNACK handling, power gating, EDC clear behavior, IOV logging, and performance counters require the SDMA 4.2.2 register specification or consuming driver code beyond this chunk.
