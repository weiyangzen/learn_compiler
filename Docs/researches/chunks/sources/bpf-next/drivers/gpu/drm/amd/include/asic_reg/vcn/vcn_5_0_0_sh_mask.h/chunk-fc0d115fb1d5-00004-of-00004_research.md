## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial view of an AMDGPU VCN 5.0.0 generated register bitfield header. This chunk defines `#define` constants for UVD/VCN memory-check interrupt status and acknowledge registers: bit shifts and masks for low/high address-range violations or read errors across VCN sub-blocks.

Important symbols include:

- `UVD_MEMCHECK_VCPU_INT_STAT__*__SHIFT` and `*_MASK`: VCPU-visible memory-check interrupt status bits.
- `UVD_MEMCHECK_VCPU_INT_ACK__*__SHIFT` and `*_MASK`: matching acknowledge bits for clearing/acknowledging those VCPU memory-check events.
- `UVD_MEMCHECK2_SYS_INT_STAT__*` / `ACK__*`: second memory-check bank for system interrupt status/acknowledge.
- `UVD_MEMCHECK2_VCPU_INT_STAT__*` / `ACK__*`: second memory-check bank for VCPU interrupt status/acknowledge.

The bitfields cover units such as `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_BSP*`, `SRE`, `IDCT`, `MPC`, `LBSI`, `RBC`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`. Each field has a shift value and a corresponding 32-bit mask using an `L` suffix, intended for register read/modify/write logic in AMDGPU driver code.

Dependencies are purely preprocessor-level: this header contributes symbolic constants and does not include functions, types, or runtime logic in this visible chunk. It is likely consumed alongside a companion offset header and AMDGPU register access helpers elsewhere, but those files are not visible here.

Integration role: this file acts as the ABI-facing hardware register description for VCN 5.0.0. Driver code can use these names to test interrupt status bits and write matching ACK bits without hard-coding raw bit positions. The `SYS` and `VCPU` variants differ in bit placement for some fields, so callers must use the register-specific macro family rather than reusing masks across registers.

Risks and notes:

- The chunk begins mid-definition with `HIFT 0x11`, so the first visible line is truncated by the chunk boundary.
- These constants are hardware-contract data; incorrect masks or shifts would cause missed interrupts, incorrect acknowledgements, or writes to reserved bits.
- `STAT` and `ACK` groups mostly mirror each other, which is useful for review but also easy to copy/paste incorrectly.
- `UVD_MEMCHECK2_SYS_*` and `UVD_MEMCHECK2_VCPU_*` assign different bit positions for `MIF_BSP2`, `MIF_BSP3`, scaler, and prefetch fields; treat them as distinct layouts.
- Study this as generated register metadata, not handwritten control flow. The key review task is consistency between field names, shifts, and masks within each register group.
