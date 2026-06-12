# Chunk Research: chunk_7310a486207a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Line range: 4947-7709

## Scope

This chunk is a generated AMD NBIO 2.3 register offset header slice. It contains preprocessor constants only: register-address macros and matching `*_BASE_IDX` macros for SR-IOV virtual-function NBIF/BIF/RCC address blocks. There are no functions, structs, storage objects, runtime branches, or direct register accesses in this range.

The range contains 2,763 lines: 2,363 `#define` lines, 200 address-block/base-address comment lines, and 200 blank lines. It starts inside the VF1 `BIFPFVFDEC1` block, after the VF1 doorbell self-ring high-register offset definition but at that register's `BASE_IDX`, and it ends inside the VF26 `BIFPFVFDEC1` block at `mmBIF_BX_DEV0_EPF0_VF26_GPU_HDP_FLUSH_DONE_BASE_IDX`.

## APIs And Register Blocks

The API surface is a large set of `mm...` offset macros consumed through AMDGPU SOC15 register helpers, usually alongside `nbio_2_3_sh_mask.h` field definitions and `nbio_2_3_default.h` reset values. Each visible register macro has a companion `*_BASE_IDX` macro selecting the register aperture/base table entry.

The visible address blocks are repeated for virtual functions under `DEV0_EPF0`:

- VF1 tail: the chunk starts at `mmBIF_BX_DEV0_EPF0_VF1_DOORBELL_SELFRING_GPA_APER_BASE_HIGH_BASE_IDX` and covers the rest of VF1's BIF PF/VF decode registers plus VF1's RCC MSI-X block.
- VF2 through VF25: complete repeated groups for `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, BIF `BIFPFVFDEC1`, and RCC `BIFDEC2`.
- VF26 start: complete `SYSPFVFDEC`, complete RCC `BIFPFVFDEC1`, and the beginning of BIF `BIFPFVFDEC1` through `GPU_HDP_FLUSH_DONE`.

For every complete VF2-VF25 group, the chunk exposes:

- System PF/VF decode MMIO index registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` at offsets `0x0000`, `0x0001`, and `0x0006`, all with base index `0`.
- RCC PF/VF decode registers: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER` at offsets `0x0085`, `0x00c0`, `0x00c3`, `0x00c4`, and `0x00c5`, all with base index `2`.
- BIF PF/VF decode registers: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell self-ring GPA aperture high/low/cntl, HDP register/memory coherency flush controls, `GPU_HDP_FLUSH_REQ`, `GPU_HDP_FLUSH_DONE`, `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, mailbox transmit/receive data words, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`, all with base index `2`.
- RCC BIFDEC2 MSI-X registers: four MSI-X vectors with address-low, address-high, message-data, and control registers at `0x0400`-`0x040f`, plus the pending-bit array `GFXMSIX_PBA` at `0x0800`, all with base index `3`.

The offsets are intentionally repeated across VF instances. The unique C identifiers encode the VF number, while the address value names the per-function register offset inside that VF's decoded view.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by code that includes this header and passes the constants to register access helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, and field helpers such as `REG_SET_FIELD`.

The implicit hardware flows represented by the register names are:

- Per-VF MMIO indirect access through `MM_INDEX`, `MM_INDEX_HI`, and `MM_DATA`.
- Per-VF doorbell aperture and self-ring aperture setup through RCC doorbell enable and BIF doorbell GPA aperture registers.
- Per-VF memory-size/configuration/identity reporting through RCC config and IOV identifier registers.
- Per-VF HDP coherency and flush flow through HDP register/memory coherency controls, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- Per-VF PF/VF mailbox flow through transmit words, receive words, mailbox control, interrupt control, and VMHV mailbox registers.
- Per-VF MSI-X interrupt programming through four GFX MSI-X vector address/data/control groups and the pending-bit array.

Ordering constraints, polling loops, access permissions, write-one-to-clear behavior, and host/VF synchronization are not encoded in this generated offset header.

## State

The chunk defines immutable compile-time constants. Runtime state represented by these constants includes:

- Addressing state: per-VF MMIO index/data windows and base-index selection for NBIO register apertures.
- Configuration state: doorbell aperture enablement, doorbell self-ring GPA base/cntl, memory-size/config-reserved registers, BME status, atomic error log, and NBIF GFX address LUT bypass state.
- Coherency/flush state: HDP register and memory coherency flush controls plus GPU HDP flush request/done status bits for engines defined in the sibling shift/mask header.
- Mailbox state: 4 transmit DWORDs, 4 receive DWORDs, valid/ack/control bits, interrupt control, and VM/hypervisor mailbox transport registers.
- Interrupt state: MSI-X vector target address low/high, message data, mask/control, and pending-bit array entries for four GFX MSI-X vectors per VF.

The macros are untyped numeric constants, so all type-safety and semantic checks depend on consumers choosing the matching ASIC generation, address space, register name, and field mask.

## Dependencies

- `nbio_2_3_sh_mask.h` supplies the field names, shifts, and masks for the registers whose offsets appear here. For example, the sibling header defines VF doorbell aperture fields, MSI-X message address/data/mask fields, and VF26 `GPU_HDP_FLUSH_DONE` CP/SDMA bits.
- `nbio_2_3_default.h` supplies reset/default values for the same VF register namespace, including both `mm..._DEFAULT` and `cfg..._DEFAULT` variants.
- Direct includes of `nbio_2_3_offset.h` in visible AMDGPU code include `amdgpu/nbio_v2_3.c`, `amdgpu/mxgpu_nv.c`, `pm/swsmu/smu11/navi10_ppt.c`, `pm/swsmu/smu11/sienna_cichlid_ppt.c`, `display/dc/resource/dcn20/dcn20_resource.c`, and `display/dc/resource/dcn303/dcn303_resource.c`.
- `nbio_v2_3.c` uses the same generated offset namespace for NBIO programming and uses the VF0 HDP memory coherency flush offset as the SR-IOV VF MMIO remap base; this chunk contains the analogous VF1-VF26 offset pattern.
- `mxgpu_nv.c` uses NBIO mailbox offsets and no-KIQ register access for PF/VF mailbox handshakes, which are the same mailbox concepts exposed repeatedly in the per-VF blocks here.
- Generated register families outside this chunk, including PF/VF0 and later VF blocks, are needed to understand the complete SR-IOV register map.

## Risks

- The chunk boundaries split register groups. VF1's `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` offset is just before the chunk, while this chunk begins with its `BASE_IDX`; VF26's BIF block continues after the chunk.
- The offset values repeat for every VF, so a typo in the VF number or address-block prefix can silently target the wrong virtual function while still using a plausible offset.
- The macros do not encode access domain. Some offsets belong to base index `0`, some to base index `2`, and MSI-X registers to base index `3`; using the right offset with the wrong base index would access a different register aperture.
- Mailbox, HDP flush, MSI-X, and doorbell registers have synchronization and side-effect semantics that are not visible in this header. Incorrect polling, acknowledgement, masking, or clear ordering can create SR-IOV host/VF communication bugs.
- Manual edits are risky because offset, default, and shift/mask generated headers must stay synchronized across all repeated VF instances.
- The per-VF blocks may be sparse by design at the chunk edges. Counting repeated macros without accounting for boundary splits can make VF1 and VF26 look inconsistent even when the complete file is consistent.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of VF1, including VF1 `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and the initial VF1 BIF `BIFPFVFDEC1` definitions through `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`.
- The following chunk contains the rest of VF26's BIF `BIFPFVFDEC1` block after `GPU_HDP_FLUSH_DONE`, plus VF26 mailbox/trans-pending/LUT entries, VF26 MSI-X entries, and subsequent VF blocks.
- VF0 is outside this chunk. It is important because `nbio_v2_3_set_reg_remap()` references `mmBIF_BX_DEV0_EPF0_VF0_HDP_MEM_COHERENCY_FLUSH_CNTL` as the VF MMIO remap offset, and the VF1-VF26 definitions here mirror that pattern.
- The field-level meanings for all registers in this chunk must be resolved in `nbio_2_3_sh_mask.h`; this offset header only gives register addresses and base indices.
- Runtime sequencing for SR-IOV mailbox handshakes, HDP flush handling, MSI-X programming, doorbell aperture setup, and VF access restrictions must be resolved in the AMDGPU NBIO/MxGPU code and firmware/host interface, not in this generated header.
