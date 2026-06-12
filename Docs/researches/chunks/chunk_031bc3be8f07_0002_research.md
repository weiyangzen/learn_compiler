# Chunk Research: chunk_031bc3be8f07_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 2277-4738

## Scope

This chunk is a middle slice of the generated AMD VCN 4.0.3 shift/mask header. It contains C preprocessor definitions for register bitfield shifts and masks, not executable C code. The range starts inside the `SCM_SUVD_CGC_CTRL` field group and ends inside `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`.

The visible content covers VCN/UVD decode-side register fields for secondary UVD clock-gating control, general-purpose VCPU/system command mailboxes, interrupt enable/status/ack routing, ring-buffer programming, decode context registers, MPEG/MPC setup, ring-buffer controller and semaphore controls, VCPU cache window programming, and the start of LMI/ADP VMID and arbitration fields.

## APIs And Data Defined

- The API surface is a set of public `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- There are 2,156 `#define` lines in this requested range.
- Shift macros encode bit positions, while mask macros encode the corresponding register bit or bit range. Consumers use these with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_P`, and direct bit operations.
- The chunk contains no include guards, typedefs, structs, functions, enums, or inline helpers.

Major visible register families include:

- SUVD clock-gating control fields for `SCM_SUVD_CGC_CTRL`, `SDB_SUVD_CGC_CTRL`, `SIT0_NXT_SUVD_CGC_CTRL`, `SIT1_NXT_SUVD_CGC_CTRL`, `SIT2_NXT_SUVD_CGC_CTRL`, `SIT_SUVD_CGC_CTRL`, `SMPA_SUVD_CGC_CTRL`, `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_MPBE0_SUVD_CGC_CTRL`, `UVD_MPBE1_SUVD_CGC_CTRL`, and `UVD_SUVD_CGC_CTRL`. These repeat a common mode-bit layout for decode/encode sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, AV1/NXT paths, FBC clocks, and `CDEFE`.
- VCPU and system mailbox/interrupt fields: `UVD_GPCOM_*`, `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_STATUS`, `UVD_VCPU_INT_ACK`, `UVD_VCPU_INT_ROUTE`, firmware-driver message fields, `UVD_SUVD_INT_*`, encoder VCPU interrupt fields, `UVD_MASTINT_EN`, and `UVD_SYS_INT_*`.
- Ring and context configuration fields: `UVD_JOB_DONE`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID*`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_RB_ARB_CTRL`, `UVD_CTX_*`, and CXW write/interrupt ID fields.
- Decode/MPC setup fields: MPEG2 error/control, frame base/pitch/width/height/picture-count fields, MPRD initial coordinates, DXVA buffer sizing, scratch registers, clock-switch handshake, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, soft-reset fields, WIG control, CGC status groups, and MPC mux/ALU/perf/index/data registers.
- VCPU cache and non-cache aperture fields in address block `aid_uvd0_ecpudec`: cache offsets/sizes 0-8, non-cache offsets/sizes, `UVD_VCPU_CNTL`, PRID/trace/indirect-index fields.
- RBC/semaphore fields in address block `aid_uvd0_uvd_rbcdec`: IB size/update, ring control, VCPU access, firmware semaphore control, read urgency, write-pointer polling, semaphore command/address/timeout controls, engine control, job start, buffer status, and swap control.
- LMI/ADP address-window fields in address block `aid_uvd0_lmi_adpdec`: many 64-bit BAR low/high registers for RE/IT/MP/CM/DB/DBW/IDCT/MPRD/MPC/RBC/LBSI/VCPU/MIF/BSP/BSD/SCLR/image-paste/privacy clients, plus `UVD_ADP_ATOMIC_CONFIG`, `UVD_LMI_ARB_CTRL2`, and the visible start of `UVD_LMI_VCPU_CACHE_VMIDS_MULTI`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly by controlling which bits AMDGPU driver code reads, sets, clears, acknowledges, or polls during VCN bring-up, clock gating, interrupt handling, firmware startup, and ring-buffer operation.

Typical consuming flow:

1. `vcn_v4_0_3.c` includes `vcn/vcn_4_0_3_offset.h` and this shift/mask header.
2. Driver code computes register addresses with `regUVD_*` offset macros and `SOC15_REG_OFFSET` or related VCN access helpers.
3. Field macros from this chunk are used to compose or inspect register values, for example clock-gating mode masks, VCPU control bits, master interrupt enables, MPC mux fields, ring-buffer controls, or LMI BAR/VMID fields.
4. Values are written through MMIO helpers or MMSCH command-table helpers, causing hardware-visible VCN state changes.

This means any incorrect mask or shift can redirect a field update within the same 32-bit register even though the C control-flow structure remains unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for VCN 4.0.3. Consumer writes affect clock-gated sub-block state, interrupt enable/status/ack bits, firmware and driver mailbox data, ring-buffer base/size/pointer behavior, decode context IDs, soft-reset state, VCPU cache mappings, semaphore behavior, MPC configuration, and LMI memory apertures.
- Many full-width address/data fields use `0xFFFFFFFFL` masks with shift `0x0`; these are halves of 64-bit GPU addresses or unstructured data registers.
- Multi-field registers use packed masks whose shifts must align exactly. Examples include interrupt source groups, cache VMID nibbles, `UVD_RB_ARB_CTRL`, `UVD_MPC_SET_MUX*`, `UVD_VCPU_CNTL`, `UVD_SOFT_RESET`, `UVD_ENC_PIPE_BUSY`, and `UVD_LMI_ARB_CTRL2`.
- Several register groups are deliberately repeated with identical or near-identical layouts across sub-block-specific names, especially SUVD CGC control and interrupt status/ack/enable groups.

## Dependencies

- Direct local consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`, both of which include this header and the matching offset header.
- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h`; this chunk only supplies bitfields, not register offsets.
- Register access depends on AMDGPU SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, `SOC15_REG_OFFSET`, DPG-mode write helpers, and MMSCH direct-write/direct-read-modify-write command builders.
- Field manipulation depends on macro naming conventions used by `REG_SET_FIELD` and `REG_GET_FIELD`: the register token and field token are pasted into `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Semantic correctness depends on the generated VCN 4.0.3 hardware register database. The header exposes no validation logic.

## Risks And Invariants

- Exact bit layout is the core invariant. A one-bit shift or mask error can enable the wrong interrupt, acknowledge the wrong status, reset the wrong block, corrupt a ring-buffer control value, or misprogram a GPU address aperture.
- Macro names are part of the compile-time API. Renaming `UVD_RBC_RB_CNTL__RB_NO_FETCH_MASK`, for example, would break token-pasting consumers even if the numeric value remained correct.
- Repeated SUVD CGC groups should remain layout-compatible where they mirror the same hardware field set. Copy/paste or generator drift in one repeated group would be easy to miss because the file is data-heavy.
- Interrupt `*_EN`, `*_STATUS`, and `*_ACK` groups often share source names but not always identical placement across system, VCPU, SUVD, and encoder paths; consumers must not assume unrelated groups have interchangeable masks.
- Full-width BAR low/high fields must stay paired with their offset macros and programming order in driver code. Incorrect low/high pairing can silently point firmware, ring, or codec clients at the wrong memory.
- `0xFFFFFFFFL` masks and high-bit masks rely on unsigned-style use in 32-bit register operations. Consumers should avoid signed arithmetic assumptions around these constants.
- The requested range begins and ends mid-group. Chunk-local tools must not treat the missing preceding `//SCM_SUVD_CGC_CTRL` line or following `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` mask lines as file-level errors.

## Unresolved Cross-Chunk References

- Lines immediately before this range contain the `//SCM_SUVD_CGC_CTRL` anchor and the prior `SAOE_SUVD_CGC_CTRL` group. This chunk starts at the first visible `SCM_SUVD_CGC_CTRL` define, not at its comment anchor.
- Lines immediately after this range complete `UVD_LMI_VCPU_CACHE_VMIDS_MULTI` with masks for cache VMIDs 4-8 and continue into `UVD_LMI_VCPU_NC_VMIDS_MULTI`.
- The first chunk of this file contains the opening license/include guard and earlier VCN/JPEG/SUVD mask groups needed for a full per-file inventory.
- Later chunks contain additional LMI, VMID, memory-controller, JPEG, RAS, and memcheck field groups plus the closing include guard.
- Field semantics such as reset polarity, write-one-to-clear behavior, and legal encoded values are not derivable from these masks alone; they require hardware documentation or the driver code paths that use each field.
