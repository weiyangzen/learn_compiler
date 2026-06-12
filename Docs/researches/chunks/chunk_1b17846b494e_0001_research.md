# Chunk Research: chunk_1b17846b494e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the first large slice of a generated AMD SDMA3 4.2.2 register shift/mask header. It contains the file license, the opening include guard `_sdma3_4_2_2_SH_MASK_HEADER`, an `addressBlock: sdma3_sdma3dec` marker, and 2,123 visible `#define` entries. There are no C functions, structs, enums, inline helpers, or executable statements.

The macro API follows the AMD generated register convention: `REGISTER__FIELD__SHIFT` names a field's low bit position and `REGISTER__FIELD_MASK` names the packed mask for that same field. Consumers combine these constants with matching address macros from `sdma3_4_2_2_offset.h` and AMDGPU register helpers to write or decode hardware MMIO state.

## APIs And Data Defined

The chunk exports field layouts for SDMA3 public, virtual-memory, interrupt, power, microcode, status, performance, and queue-context registers.

Early public and virtualization registers include `SDMA3_UCODE_ADDR`, `SDMA3_UCODE_DATA`, `SDMA3_VM_CNTL`, `SDMA3_VM_CTX_LO/HI`, `SDMA3_ACTIVE_FCN_ID`, `SDMA3_VM_CTX_CNTL`, `SDMA3_VIRT_RESET_REQ`, and `SDMA3_VF_ENABLE`. These describe microcode upload data, VM command context, active VF/PF identity, VF reset requests, and VF enable state.

Register-type bitmap groups `SDMA3_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA3_PUB_REG_TYPE0` through `TYPE3` map many individual SDMA3 registers to one bit each. These are metadata-style fields used to describe which context or public registers exist in a type bucket, including GFX context registers, public status/configuration registers, UTCL1 registers, physical address registers, performance registers, IOV violation logs, and reserved areas.

Global SDMA3 control and observation registers in this range include `SDMA3_MMHUB_CNTL`, `SDMA3_CONTEXT_GROUP_BOUNDARY`, `SDMA3_POWER_CNTL`, `SDMA3_CLK_CTRL`, `SDMA3_CNTL`, `SDMA3_CHICKEN_BITS`, `SDMA3_GB_ADDR_CONFIG`, `SDMA3_GB_ADDR_CONFIG_READ`, `SDMA3_RB_RPTR_FETCH*`, `SDMA3_IB_OFFSET_FETCH`, `SDMA3_PROGRAM`, `SDMA3_STATUS_REG`, `SDMA3_STATUS1_REG`, `SDMA3_STATUS2_REG`, and `SDMA3_STATUS3_REG`. These cover unit IDs, memory power behavior, clock override bits, trap/interrupt/context-switch enables, copy-engine tuning, address geometry, ring and IB fetch offsets, command stream data, idle/full/stall/status bits, and command-operation status.

The chunk also defines controls for burst/page settings, microcode checksum, F32 halt/step/freeze state, scheduling quanta `PHASE0/1/2_QUANTUM`, EDC/ECC configuration and counters, atomic loop/preop registers, UTCL1 retry/watermark/status/invalidate/XNACK/page/timeout registers, relaxed-ordering LUT bits, physical address decode fields, error logging, dummy/public scratch registers, performance monitor/counter fields, credit controls, GPU IOV violation logging, ULV state, and EA double-bit address registers.

Starting at line 1072, the chunk switches into repeated queue context blocks. It fully covers the GFX and PAGE queue blocks and RLC queue blocks 0 through 4, then covers most of RLC5 through `SDMA3_RLC5_MIDCMD_DATA8`; line 2570 is only the `//SDMA3_RLC5_MIDCMD_CNTL` heading. Each queue block repeats the same conceptual register families: ring-buffer control/base/read/write pointers, write-pointer polling control and polling addresses, IB control/base/offset/read pointer/size, skip count, context status, doorbell and doorbell log/offset, watermark, CSA address, IB sub-remaining size, preempt request, dummy register, AQL control, minor pointer update, mid-command data slots 0-8, and mid-command control.

## Control Flow

There is no runtime control flow in this header chunk. The only preprocessor flow visible is the opening include guard. No conditional register variants are selected inside the range.

Typical downstream flow is indirect:

1. A C file includes `sdma3_4_2_2_offset.h` for `mmSDMA3_*` addresses and this header for `SDMA3_*__SHIFT`/`MASK` fields.
2. Driver code builds register values with token-pasting helpers such as `REG_SET_FIELD`, or with explicit mask/shift operations.
3. The values are written to SDMA3 MMIO registers or read back and decoded for diagnostics, queue management, reset, interrupt, and virtualization paths.

For queue contexts, the visible field groups describe state-machine inputs and observations rather than local software branching: enabling an RB/IB, selecting VMID and privilege, polling or capturing doorbells, checking selected/idle/expired/preempted context states, requesting IB preemption, and saving mid-command state for preemption or world switch.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes. Its constants describe mutable SDMA3 hardware state.

The public/global register fields affect microcode loading, VM command context, SR-IOV/VF behavior, memory-hub integration, clock and memory power handling, SDMA command execution, ring/IB fetch positions, interrupt enables, atomic completion behavior, UTCL1 translation retry/invalidation/XNACK behavior, error reporting, performance counters, and IOV violation state.

The queue-context field families describe per-queue scheduling and command-processing state for GFX, PAGE, and RLC queues. The repeated RB/IB fields hold command buffer addresses and read/write positions; status fields expose queue progress and preemption readiness; doorbell fields connect CPU/KFD writes to GPU queue wakeup; CSA and mid-command fields support context save/restore and mid-command preemption.

Because all definitions are compile-time constants, the local failure mode is not memory corruption in this file. The practical failure mode is incorrect hardware programming or decoding in consumers if a mask, shift, register name, or repeated queue suffix is wrong.

## Dependencies

Direct exact-header consumers visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`; both include `sdma3/sdma3_4_2_2_offset.h` and `sdma3/sdma3_4_2_2_sh_mask.h`.

The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_offset.h`. This chunk cannot identify absolute MMIO addresses by itself because it defines fields only, not `mmSDMA3_*` address constants or base indexes.

AMDGPU register helper dependencies are outside the chunk. The names are structured for helpers that expect paired `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. Renaming a field or register is therefore an API change even when the numeric value is unchanged.

The visible SDMA3 register families correspond closely to sibling generated headers for SDMA0-SDMA7 and other ASIC generations. Those siblings are useful for pattern comparison, but this file's numeric contract is specific to SDMA3 4.2.2 and must stay aligned with its matching offset header and hardware database.

`amdgpu_amdkfd_arcturus.c` uses SDMA engine/queue address spacing with `mmSDMA3_RLC0_RB_CNTL` to derive per-engine RLC queue offsets. This chunk supplies the fields for the queue registers around those offsets, while the actual address arithmetic comes from the offset header.

## Risks And Invariants

Exact numeric fidelity is the core invariant. A wrong mask or shift can silently set, preserve, or decode an unrelated hardware field.

Macro spelling is part of the API. Token-pasting register helpers and generated register tables depend on exact `SDMA3_*__FIELD__SHIFT` and `SDMA3_*__FIELD_MASK` names.

Repeated queue blocks must stay structurally aligned across GFX, PAGE, and RLC0-RLC5. Copy/paste drift in fields such as `RB_ENABLE`, `RB_SIZE`, `CMD_VMID`, `CONTEXT_STATUS`, `DOORBELL`, `AQL_PACKET_SIZE`, or `MIDCMD_CNTL` would compile but target the wrong semantic bit for one queue family.

Several fields are address or offset fields with alignment encoded in the low-bit shift and mask, such as RB read-pointer writeback addresses, IB base low fields, CSA addresses, and doorbell offsets. Consumers must preserve those alignment constraints and not treat all fields as arbitrary unshifted values.

Full-width masks such as `0xFFFFFFFFL` are common for data, addresses, counters, and dummy registers. Code that assumes every macro represents a narrow bit flag can mis-handle these registers.

Reserved masks are explicitly defined in several groups. Consumers should not write reserved bits casually; preserving hardware-defined reserved behavior is especially relevant for generated ASIC headers.

This file is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, sibling engine headers, and the matching offset header.

## Unresolved Cross-Chunk References

The chunk ends on line 2570 at the `SDMA3_RLC5_MIDCMD_CNTL` comment only. The shift and mask definitions for that register begin on lines 2571-2578, outside this chunk.

The rest of the file after this chunk continues with RLC6 and likely additional RLC queue register blocks, plus the closing include guard. Those later queue instances are needed to assess full per-engine/per-queue symmetry.

The matching `sdma3_4_2_2_offset.h` file is required to map these fields to concrete MMIO addresses and base indexes. This chunk only names bit positions and masks.

The actual SDMA programming, queue load, reset, golden-setting, interrupt, and KFD paths are outside this chunk. The visible macros describe the contract those paths use but do not show when fields are written, which fields are read-only, or what sequencing constraints the hardware requires.
