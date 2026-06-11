## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`

This chunk is a generated-style AMD VCN 3.0.0 register bitfield mask/shift header. It defines preprocessor constants for UVD/VCN memory-check interrupt registers and interrupt-helper semaphore control fields. There is no executable logic here; the file supplies ABI-relevant hardware register layout constants used by DRM/AMDGPU code when programming or decoding VCN registers.

Important symbols are grouped by register comments:

- `UVD_MEMCHECK_SYS_INT_ACK__*`: acknowledge bits for low/high memory-check errors across blocks such as `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_DBW`, `MIF_CM_COLOC`, `MIF_BSP0`, `MIF_BSP1`, `SRE`, and `IT_RD`.
- `UVD_MEMCHECK_VCPU_INT_EN__*`: enable bits for VCPU-visible memory-check error interrupts, including additional read-path blocks like `CM_RD`, `DB_RD`, `MIF_RD`, `IDCT_RD`, `MPC_RD`, `LBSI_RD`, `RBC_RD`, `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- `UVD_MEMCHECK_VCPU_INT_STAT__*` / `ACK__*`: status and acknowledge masks for VCPU interrupt reporting.
- `UVD_MEMCHECK2_SYS_INT_STAT__*` / `ACK__*`: second memory-check status/ack register set for read-path and scaler/prefetch-related errors.
- `UVD_MEMCHECK2_VCPU_INT_STAT__*` / `ACK__*`: VCPU-facing version of the second memory-check register set.
- `UVD_IH_SEM_CTRL__*`: interrupt-handler/semaphore control fields, including stall enables, clean status bits, `IH_VMID`, `IH_USER_DATA`, and `IH_RINGID`.

Each field has both a `__SHIFT` constant and a corresponding `_MASK`. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is typical for AMD register headers and supports read-modify-write helpers elsewhere in the driver.

Dependencies are implicit: consumers need the matching address/header definitions for the actual register offsets, likely from companion VCN 3.0.0 register headers. This file itself only provides bit positions and masks and depends only on the C preprocessor.

Integration role: these constants let driver code enable, inspect, and acknowledge VCN memory-check interrupts without hardcoding bit positions. Because these values describe hardware ABI, correctness matters more than style; even a one-bit mismatch can cause missed interrupts, incorrectly acknowledged faults, or writes to reserved fields.

Risks and study notes:

- This is partial file context; earlier register definitions and include guards are not visible except the final `#endif`.
- Several related SYS and VCPU registers share similar field names but differ in bit positions, especially `UVD_MEMCHECK2_SYS_*` versus `UVD_MEMCHECK2_VCPU_*` for `MIF_BSP2`, `MIF_BSP3`, scaler, and prefetch fields. Callers must not substitute masks across register families.
- High-bit masks use `L` suffix values such as `0x80000000L`; code should use unsigned/register-width-safe types when combining or shifting these values.
- Gaps in bit allocation are intentional hardware layout details, for example missing bits between `LBSI_RD` and `RBC_RD` in some registers. Avoid compacting or regenerating these manually without the hardware source data.
