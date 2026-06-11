## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial header view for AMD VCN 5.0.0 register field definitions, specifically shift and mask macros for the `uvd_uvddec` address block. This chunk is purely preprocessor data: no functions, structs, includes, or executable logic are visible.

Purpose: provides named bit positions and bit masks for programming or decoding VCN/UVD clock-gating and top-control registers. Each field generally appears as a paired `__SHIFT` and `__MASK` macro, e.g. `UVD_CGC_GATE__SYS__SHIFT` with `UVD_CGC_GATE__SYS_MASK`.

Important symbols/configuration:
- Include guard: `_vcn_5_0_0_SH_MASK_HEADER`.
- `UVD_TOP_CTRL`: `STANDARD`, `STD_VERSION`.
- `UVD_CGC_GATE`: clock gate enable bits for blocks such as `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `VCPU`, `MMSCH`, `LCM0/1`, `MIF`, `VREG`, `PE`, `PPU`.
- `UVD_CGC_CTRL`: dynamic clock mode, gate/off delay fields, and per-block clock-gating mode bits.
- Repeated `*_SUVD_CGC_GATE` families: `AVM`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD`.
- Repeated `*_SUVD_CGC_GATE2` families define secondary gate bits such as `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, and `SIT_NXT_*`.
- Repeated `*_SUVD_CGC_CTRL` families define mode bits for the same SUVD subblocks plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Chunk ends mid-definition at `SMP_SUVD_CGC_CTRL__SITE_`, so the file is incomplete in this prompt.

Dependencies: none visible inside the chunk. It is a standalone macro header intended to be included by driver code or companion generated register-address headers.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants to construct 32-bit MMIO register values, isolate fields from register reads, or configure per-engine clock gating for AMD VCN 5.0.0 hardware.

Risks:
- Values must match hardware documentation exactly; a wrong bit mask can silently program the wrong hardware block.
- Heavy repetition across register families makes copy-generation errors hard to spot manually.
- High-bit masks such as `0x80000000L` depend on consumers treating values as register-width bit patterns, not signed arithmetic values.
- Because this chunk is partial, consumers and later definitions cannot be assessed here.

Study notes:
- Read macros by register prefix first, then field name: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `*_GATE` appears to represent block-level gate bits, while `*_CTRL` appears to represent mode/control bits for those blocks.
- AV1-related fields are prominent in both primary and secondary SUVD gate/control groups: `SRE_AV1`, `SCM_AV1`, `SIT_AV1`, `SDB_AV1`, `SRE_AV1_ENC`.
- This file should be treated as generated hardware metadata rather than hand-maintained business logic.
