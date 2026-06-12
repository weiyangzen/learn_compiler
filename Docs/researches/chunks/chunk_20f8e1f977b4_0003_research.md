# Chunk Research: chunk_20f8e1f977b4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Line range: 5087-5530

## Scope

This chunk is the closing slice of the generated VCN 3.0.0 shift/mask header. It is data-only C preprocessor content: no structs, enums, functions, inline helpers, or executable statements are defined here.

The visible definitions cover the tail of `UVD_MEMCHECK_SYS_INT_STAT`, complete field definitions for `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_EN`, `UVD_MEMCHECK_VCPU_INT_STAT`, `UVD_MEMCHECK_VCPU_INT_ACK`, `UVD_MEMCHECK2_SYS_INT_STAT`, `UVD_MEMCHECK2_SYS_INT_ACK`, `UVD_MEMCHECK2_VCPU_INT_STAT`, `UVD_MEMCHECK2_VCPU_INT_ACK`, and the final `UVD_IH_SEM_CTRL` register field block. The chunk ends with the file's closing `#endif`.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants provide bit positions inside a 32-bit MMIO register.
- `_MASK` constants provide the corresponding bit masks, with values expressed as long integer hex constants.
- The chunk starts mid-register at the last six masks for `UVD_MEMCHECK_SYS_INT_STAT`: `MIF_BSP1`, `SRE`, and `IT_RD` low/high error masks.
- `UVD_MEMCHECK_SYS_INT_ACK`, `UVD_MEMCHECK_VCPU_INT_STAT`, and `UVD_MEMCHECK_VCPU_INT_ACK` share the same 28-bit low/high field layout for RE, IT, MP, DB, DBW, CM, MIF_REF, VCPU, MIF_DBW, MIF_CM_COLOC, MIF_BSP0, MIF_BSP1, SRE, and IT_RD. The layout uses bits 0-25 and bits 30-31, leaving bits 26-29 unused in these visible blocks.
- `UVD_MEMCHECK_VCPU_INT_EN` exposes enable bits for both the first memcheck group and additional read/BSP/scaler/prefetch paths: RE through SRE at bits 0-12, IT_RD at bit 15, CM_RD through LBSI_RD at bits 16-21, then RBC_RD and MIF_BSP2/MIF_BSP3/MIF_SCLR/MIF_SCLR2/PREF at bits 24-29.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` define a second system interrupt status/ack layout for CM_RD, DB_RD, MIF_RD, IDCT_RD, MPC_RD, LBSI_RD, RBC_RD, MIF_BSP2, MIF_BSP3, MIF_SCLR, MIF_SCLR2, and PREF low/high fields. In these system-level memcheck2 blocks, MIF_BSP2 starts at bit 22 and PREF occupies bits 30-31.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` define a related VCPU-facing memcheck2 layout. Here MIF_BSP2 starts at bit 18 and PREF occupies bits 26-27, so the bit positions intentionally differ from the memcheck2 system-level blocks.
- `UVD_IH_SEM_CTRL` defines interrupt-handler/semaphore control fields: single-bit stall/status-clean fields at bits 0-3, `IH_VMID` in bits 4-7, `IH_USER_DATA` in bits 8-19, and `IH_RINGID` in bits 20-27.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by VCN/JPEG driver code through register read/modify/write helpers and token-pasting register-field helper macros.

The typical consuming flow is:

1. VCN 3.0 code includes `vcn_3_0_0_offset.h` and this matching `vcn_3_0_0_sh_mask.h`.
2. A caller reads or writes an indexed MMIO register using the offset macro from the offset header.
3. Field helper macros combine the shift and mask constants from this file to extract, clear, set, acknowledge, or enable specific interrupt/status bits.
4. The resulting value is written back to hardware or interpreted as VCN memory-check/interrupt state.

The status/ack pairs imply a hardware flow even though no code appears here: status fields report low/high memory-check errors, enable fields gate whether those errors signal through a VCPU path, and ack fields provide the bit positions used to clear or acknowledge the reported conditions.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to manipulate VCN MMIO register fields.
- Hardware state affected by consumers includes VCN/UVD memory-check interrupt status, interrupt acknowledgement, VCPU interrupt enable/status/ack state, and interrupt-handler semaphore routing metadata.
- The `*_STAT` masks are read-side state descriptions: consumers can test whether a specific low/high error condition is present.
- The `*_ACK` masks are write-side state descriptions: consumers can acknowledge specific error conditions by writing the correct bit pattern.
- The `*_INT_EN` masks are configuration state descriptions: consumers can enable or disable propagation of selected memory-check error classes.
- The `UVD_IH_SEM_CTRL` masks describe packed state for stall enables, clean-status flags, VMID, user data, and ring ID fields carried through the interrupt/semaphore path.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.c` includes this header for VCN 3.0 register-field definitions.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c` also includes this header for the JPEG block associated with VCN 3.0-era ASICs.
- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_offset.h`; this chunk provides bit positions and masks but not register addresses.
- Consumers depend on AMDGPU register access helpers and local field macros that combine offset, mask, and shift definitions into MMIO read/write/update operations.
- Neighbor VCN generated headers such as `vcn_2_6_0_sh_mask.h`, `vcn_4_0_0_sh_mask.h`, `vcn_4_0_3_sh_mask.h`, and later VCN versions expose similar register families, but their bit assignments are not automatically interchangeable with this VCN 3.0.0 contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently acknowledge, enable, disable, or test the wrong hardware interrupt bit while still compiling.
- Shift and mask pairs must remain consistent. For single-bit fields, each mask should equal `1 << shift`; for packed fields such as `IH_VMID`, `IH_USER_DATA`, and `IH_RINGID`, the mask width must match the documented bit range.
- The chunk begins in the middle of `UVD_MEMCHECK_SYS_INT_STAT`; line-local validators must account for the missing earlier shift and mask definitions from the prior chunk.
- Similar-looking status and ack blocks should not be blindly normalized. `UVD_MEMCHECK2_SYS_*` and `UVD_MEMCHECK2_VCPU_*` both describe CM_RD/DB_RD/MIF_RD/etc. fields, but MIF_BSP2 and later fields use different bit positions in the system and VCPU layouts.
- Several layouts intentionally leave bit gaps, such as bits 26-29 in the first memcheck status/ack blocks, bits 13-14 and 22-23 in `UVD_MEMCHECK_VCPU_INT_EN`, bits 12-15 and 18-21 in memcheck2 system blocks, and bits 12-15/28-31 in memcheck2 VCPU blocks. Gap-filling edits would likely corrupt the hardware contract.
- The macros use exact generated names. Token-pasting or explicit field helper users can break if suffixes like `LO_ERR`, `HI_ERR`, `LO_ACK`, `HI_ACK`, or `_ERR_EN` are renamed even when numeric values are preserved.
- Because this is a generated ASIC register header, manual edits are high risk unless backed by the authoritative register database or a documented hardware erratum.

## Unresolved Cross-Chunk References

- Earlier lines of `vcn_3_0_0_sh_mask.h` contain the license, include guard opening, address-block comments, all prior VCN field groups, and the beginning of `UVD_MEMCHECK_SYS_INT_STAT`; this chunk only sees its trailing masks.
- Register addresses for the visible field groups are outside this chunk in `vcn_3_0_0_offset.h`, including offsets for `ixUVD_MEMCHECK_*` and `ixUVD_IH_SEM_CTRL`.
- Runtime behavior is outside this header in VCN/JPEG implementation files and common AMDGPU MMIO helper code. This chunk alone cannot show which of these memcheck and IH semaphore fields are actively programmed on each ASIC.
- The authoritative source generator or hardware register database that explains reserved gaps and the different system-versus-VCPU memcheck2 layouts is not visible in this repository chunk.
