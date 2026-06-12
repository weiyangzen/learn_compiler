# Chunk Research: chunk_cdb4d9d65121_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 7375-7666

## Scope

This chunk is the final slice of the generated AMD VCN 5.0.0 shift/mask header. It contains preprocessor `#define` constants for UVD/VCN memory-check interrupt status and acknowledge register fields, followed by the closing `#endif` for the header guard. There are no C functions, structs, enums, declarations, branches, loops, or executable statements in this range.

The range starts in the middle of the `UVD_MEMCHECK_VCPU_INT_STAT` register-field block, after earlier shift definitions for the same register. It then defines the full visible mask half of `UVD_MEMCHECK_VCPU_INT_STAT`, the full `UVD_MEMCHECK_VCPU_INT_ACK` block, and the complete `UVD_MEMCHECK2_{SYS,VCPU}_INT_{STAT,ACK}` blocks.

## APIs And Data Defined

- The public API is generated C preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define bit positions for single-bit fields in 32-bit memory-check interrupt registers.
- `_MASK` values define the corresponding pre-positioned bit masks.
- These are field-layout constants, not MMIO offsets. The matching offset constants for this ASIC generation are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`, where the related registers are `ixUVD_MEMCHECK_VCPU_INT_STAT`, `ixUVD_MEMCHECK_VCPU_INT_ACK`, `ixUVD_MEMCHECK2_SYS_INT_STAT`, `ixUVD_MEMCHECK2_SYS_INT_ACK`, `ixUVD_MEMCHECK2_VCPU_INT_STAT`, and `ixUVD_MEMCHECK2_VCPU_INT_ACK`.
- `UVD_MEMCHECK_VCPU_INT_STAT` exposes low/high error bits for older memory-check sources: `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_DBW`, `MIF_CM_COLOC`, `MIF_BSP0`, `MIF_BSP1`, `SRE`, and `IT_RD`.
- `UVD_MEMCHECK_VCPU_INT_ACK` mirrors those same sources as acknowledge bits, using identical bit positions and masks to the visible status layout.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` define a second memory-check interrupt register family for system-side read errors and acknowledgements: `CM_RD`, `DB_RD`, `MIF_RD`, `IDCT_RD`, `MPC_RD`, `LBSI_RD`, `RBC_RD`, `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` define the VCPU-side version of the same second memory-check family. They use the same field names as the SYS variants but a different packed placement for the later fields.

## Control Flow

This chunk has no local runtime control flow. It affects driver behavior indirectly:

1. VCN 5.0.0 driver code or diagnostics include this header with the matching offset header.
2. Register helper macros can token-paste register and field names to find the visible `_MASK` and `__SHIFT` constants.
3. Consumers use the constants to test status bits, compose acknowledge writes, or extract individual memory-check interrupt causes from a 32-bit register value.
4. MMIO access is performed elsewhere through AMDGPU register read/write helpers; this header only supplies compile-time bit layout.

No direct references to these exact `UVD_MEMCHECK*INT*` field macros were visible under the local AMDGPU/KFD C source tree during this chunk research, so they appear to be generated hardware ABI definitions that may be used by future code, debug paths, tooling, or downstream consumers.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Status macros describe latched memory-check error state for VCN/UVD sub-blocks. Names indicate low/high address-bound or region errors for memory clients such as command/message blocks, database paths, bitstream paths, scaler paths, prefetch, reference/MIF paths, and the VCPU.
- Acknowledge macros describe bits likely written by consumers to clear or acknowledge matching interrupt status. The exact write-one-to-clear or write semantics are not stated in this chunk and must be taken from hardware documentation or consumer code.
- `UVD_MEMCHECK_VCPU_INT_STAT` and `UVD_MEMCHECK_VCPU_INT_ACK` are symmetric in the visible range: each error source has the same bit index and mask in the status and ack register.
- `UVD_MEMCHECK2_SYS_INT_STAT` and `UVD_MEMCHECK2_SYS_INT_ACK` are also symmetric with each other.
- `UVD_MEMCHECK2_VCPU_INT_STAT` and `UVD_MEMCHECK2_VCPU_INT_ACK` are symmetric with each other, but not with the SYS variant for all fields. In SYS, `MIF_BSP2` starts at bit 22 and the final fields run through bits 30-31; in VCPU, `MIF_BSP2` starts at bit 18 and the final fields end at bits 26-27.
- Several bit positions are intentionally unused or reserved in the visible maps. For example, `UVD_MEMCHECK_VCPU_INT_*` skips bits 26-29, `UVD_MEMCHECK2_SYS_INT_*` skips bits 12-15 and 18-21, and `UVD_MEMCHECK2_VCPU_INT_*` skips bits 12-15 and 28-31.

## Dependencies

- Direct dependency: the C preprocessor and compile-time constant folding.
- Matching register offsets: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h` supplies the `ix...` offsets for these register names.
- Consumer helpers: AMDGPU-style field macros and MMIO helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and related indexed-register accessors can consume the shift/mask definitions.
- Cross-version context: earlier VCN headers, including `vcn_3_0_0_sh_mask.h`, `vcn_4_0_0_sh_mask.h`, and `vcn_4_0_3_sh_mask.h`, contain similar `UVD_MEMCHECK*` families. They are useful for comparison but are not authoritative for VCN 5.0.0 field placement.
- Semantic dependency: hardware documentation or generated AMD register database data is needed for reset values, legal write values, interrupt-clear behavior, and the exact meaning of each memory-check client abbreviation.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift can make interrupt handling read the wrong memory-check source or acknowledge the wrong error bit.
- Every visible field should keep its status/ack pairing within the same register family. The chunk shows exact symmetry for `VCPU_INT_STAT` versus `VCPU_INT_ACK`, `MEMCHECK2_SYS_INT_STAT` versus `MEMCHECK2_SYS_INT_ACK`, and `MEMCHECK2_VCPU_INT_STAT` versus `MEMCHECK2_VCPU_INT_ACK`.
- SYS and VCPU layouts in the `MEMCHECK2` family must not be assumed identical. The names are similar, but the bit positions diverge for `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- High-bit masks such as `0x80000000L` are expected for bit 31 fields like `IT_RD_HI_ERR`, `IT_RD_HI_ACK`, `PREF_HI_ERR`, and `PREF_HI_ACK`.
- Reserved gaps are meaningful. Filling or compacting skipped bit ranges would change the hardware ABI.
- Because these constants describe interrupt status and acknowledgement registers, incorrect use can cause lost error reporting, uncleared interrupts, false diagnostics, or acknowledgements against the wrong VCN memory client.
- Manual edits to generated shift/mask headers are high risk unless regenerated and checked against the matching VCN 5.0.0 offset header and ASIC register source.

## Unresolved Cross-Chunk References

- Lines before 7375 contain the earlier `UVD_MEMCHECK_VCPU_INT_STAT` shift definitions for `RE` through `MIF_CM_COLOC`. This chunk begins at `MIF_BSP0_LO_ERR__SHIFT`, so the full status block requires the previous chunk.
- The previous chunk also contains the end of `UVD_MEMCHECK_VCPU_INT_EN`, which likely controls whether these memory-check interrupt sources can signal.
- The file prologue, include guard name, license, and generation metadata are outside this chunk. This chunk only shows the final `#endif`.
- Register addresses are not defined here; the corresponding `ixUVD_MEMCHECK*` offsets live in `vcn_5_0_0_offset.h`.
- Runtime code that sequences status reads, interrupt enables, and ack writes is outside this chunk. This range does not prove whether ack bits are write-one-to-clear, write-one-to-ack, or have other hardware side effects.
- Complete per-file analysis should merge this report with adjacent chunk reports to verify that the partially split `UVD_MEMCHECK_VCPU_INT_STAT` block is complete and that the header guard/prologue matches the closing `#endif`.
