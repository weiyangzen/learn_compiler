# Chunk Research: chunk_82cfa0ac1ef5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Line range: 1-2276

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.3 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_4_0_3_SH_MASK_HEADER` include guard, identifies the `aid_uvd0_uvddec` address block, and defines bitfield constants for VCN/UVD clock-gating and top-control registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible register families are `UVD_TOP_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many repeated `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2` register maps, and the beginning of repeated `*_SUVD_CGC_CTRL` register maps. The chunk ends at line 2276 immediately after `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT`, so the `SCM_SUVD_CGC_CTRL` block is incomplete in this chunk.

## APIs And Data Defined

- The public API surface is a generated macro set named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The range contains 2,200 visible `#define` lines: 1,100 `__SHIFT` macros, 1,099 `_MASK` macros, and the include-guard definition. The shift/mask imbalance is caused by the chunk ending at the first shift macro of `SCM_SUVD_CGC_CTRL`.
- `UVD_TOP_CTRL` exposes `STANDARD` and `STD_VERSION` fields.
- `UVD_CGC_GATE` exposes first-level UVD clock-gate bits for `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, `UDEC_RE`, `UDEC_CM`, `UDEC_IT`, `UDEC_DB`, `UDEC_MP`, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` exposes dynamic clock control fields, delay timers, and per-block clock-gating mode bits such as `SYS_MODE`, `UDEC_MODE`, `MPEG2_MODE`, `REGS_MODE`, `RBC_MODE`, `LMI_*_MODE`, `WCB_MODE`, `VCPU_MODE`, and `MMSCH_MODE`.
- The first `*_SUVD_CGC_GATE` pattern maps a full 32-bit gate register with fields for video subblocks and codecs: `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 variants, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, and `SMPA`.
- That 32-bit `*_SUVD_CGC_GATE` pattern is repeated for many register prefixes visible in this chunk: `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`.
- The `*_SUVD_CGC_GATE2` pattern provides a second gate register for newer or auxiliary units: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_CMN`, `SIT_NXT_DEC`, and `SIT_NXT_ENC`. `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` visibly stop at `CDEFE`, unlike most other prefixes in this range.
- The `*_SUVD_CGC_CTRL` pattern maps software/dynamic mode control fields for similar subblocks: `SRE_MODE`, `SIT_MODE`, `SMP_MODE`, `SCM_MODE`, `SDB_MODE`, `SCLR_MODE`, `UVD_SC_MODE`, `ENT_MODE`, `IME_MODE`, `SITE_MODE`, `EFC_MODE`, `SAOE_MODE`, `SMPA_MODE`, `MPBE0_MODE`, `MPBE1_MODE`, `SIT_AV1_MODE`, `SDB_AV1_MODE`, `MPC1_MODE`, `AVM_0_MODE`, `AVM_1_MODE`, `SIT_NXT_*_MODE`, `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence execution only when included by driver code that reads, masks, shifts, and writes VCN/JPEG MMIO registers.

The typical consuming flow is:

1. VCN 4.0.3 code includes `vcn_4_0_3_offset.h` for register addresses and this `vcn_4_0_3_sh_mask.h` header for bit fields.
2. Driver code reads a register with helpers such as `RREG32_SOC15(...)`.
3. The code sets or clears fields with constants from this header, for example `UVD_CGC_CTRL__CLK_GATE_DLY_TIMER__SHIFT`, `UVD_CGC_CTRL__MMSCH_MODE_MASK`, or `UVD_SUVD_CGC_GATE__SRE_MASK`.
4. The updated value is written back with helpers such as `WREG32_SOC15(...)` or staged through MMSCH indirect write helpers.

This chunk therefore controls clock-gating behavior indirectly: the numeric bit positions and masks determine which VCN/SUVD hardware blocks are gated, ungated, or placed in software/dynamic mode during initialization, power management, suspend/resume, and SR-IOV setup paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to manipulate hardware register state.
- Visible fields affect VCN top identification/version state, UVD clock-gate enables, clock-gate delay timers, and SUVD sub-block clock-gating mode.
- Hardware state affected by consumers includes decode/encode subblocks such as UDEC, MPEG2, RBC, LMI, MPC, VCPU, MMSCH, SRE/SIT/SMP/SCM/SDB, AV1/VP9/H.264/HEVC-specific units, MPBE instances, AVM instances, CDEFE, EFC, SAOE, and FBC clocks.
- The repeated maps imply a regular hardware schema across several SUVD register instances. Consumers can write similar bit patterns to multiple registers, but correctness still depends on each prefix naming the intended register address from the matching offset header.

## Dependencies

- Direct consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_3.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`; both include `vcn/vcn_4_0_3_offset.h` and `vcn/vcn_4_0_3_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h`, supplies the `reg...`/address constants for the registers whose fields are defined here.
- Register access depends on SOC15 AMDGPU helper macros and functions such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_WAIT_ON_RREG`, `SOC15_REG_OFFSET`, and MMSCH indirect write paths.
- `vcn_v4_0_3.c` visibly uses this chunk's `UVD_CGC_CTRL`, `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SUVD_CGC_CTRL` field macros in clock-gating setup and control paths.
- Nearby generated VCN mask headers for other IP revisions define similar names, but this file is the VCN 4.0.3-specific hardware contract and should not be freely substituted with another revision.

## Risks And Invariants

- The main invariant is exact hardware-register-map fidelity. A one-bit error in a `__SHIFT` or `_MASK` macro can gate the wrong block, leave a block powered unexpectedly, or break power-management sequencing.
- Shift and mask pairs must stay synchronized. For a single-bit field, the mask should match `1 << shift`; for multi-bit fields, the mask width must match the hardware field.
- Token-pasting and direct macro users require exact macro spelling. Renaming a field or changing a prefix can break compilation even when the numeric value is unchanged.
- The repeated `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` blocks look mechanically identical, but there are visible exceptions such as the shorter `UVD_MPBE0/1_SUVD_CGC_GATE2` maps. Bulk edits or generated-regeneration checks must preserve those exceptions.
- These definitions are shared by normal MMIO programming and MMSCH/SR-IOV-style programming paths. A bad mask can affect both bare-metal and virtualized initialization paths.
- Chunk-local validation will report `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT` as unmatched because the rest of that register block starts after line 2276.
- The include guard opens in this chunk and closes later in the file, so this range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `SCM_SUVD_CGC_CTRL` is outside this range; its remaining shift macros, mask macros, and any following `*_SUVD_CGC_CTRL` blocks must be read from the next chunk.
- Later chunks are needed to see the rest of the generated VCN 4.0.3 field map, including non-clock-gating registers and the closing `#endif`.
- This chunk defines bit positions but not register addresses; address resolution depends on `vcn_4_0_3_offset.h`.
- The actual runtime sequencing for enabling/disabling clock gates is outside this header, primarily in `vcn_v4_0_3.c`, `jpeg_v4_0_3.c`, and shared AMDGPU SOC15/MMIO helpers.
- The generator or hardware register database that produced the repeated maps is not visible here, so the authoritative rationale for field omissions, reserved bit gaps, and prefix-specific differences remains external.
