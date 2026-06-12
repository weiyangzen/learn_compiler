# Chunk Research: chunk_780465b578cc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_sh_mask.h`
Line range: 1-2276

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.0 shift/mask header for the `uvd0_uvddec` address block. It contains the AMD MIT-style license, opens the `_vcn_4_0_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor API. It has no functions, structs, enums, inline helpers, or executable statements. It covers early VCN/UVD clock-gating and scalable-UVD clock-gating registers: `UVD_TOP_CTRL`, top-level `UVD_CGC_GATE` and `UVD_CGC_CTRL`, repeated `*_SUVD_CGC_GATE` groups, repeated `*_SUVD_CGC_GATE2` groups, and the start of repeated `*_SUVD_CGC_CTRL` groups. The chunk ends at line 2276 inside `SCM_SUVD_CGC_CTRL`, after only the first `SRE_MODE__SHIFT` macro of that register group.

## APIs And Data Defined

- Public API surface consists of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible range has 2,200 `#define` lines: 1 include-guard macro, 1,100 shift macros, and 1,099 mask macros. The shift/mask count is intentionally imbalanced because the requested chunk ends before the `SCM_SUVD_CGC_CTRL__SRE_MODE_MASK` and the rest of that group.
- `UVD_TOP_CTRL` exposes `STANDARD` and `STD_VERSION` fields.
- `UVD_CGC_GATE` exposes gate bits for major UVD blocks: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, UDEC subblocks, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` exposes global/dynamic clock-gating controls: `DYN_CLOCK_MODE`, `CLK_GATE_DLY_TIMER`, `CLK_OFF_DELAY`, and per-block `*_MODE` bits for the same UVD clock domains.
- Full-width `*_SUVD_CGC_GATE` groups repeat a 32-bit gate layout for many SUVD blocks, including `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Their fields span common codec/pipeline domains such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 variants, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, `SCM_AV1`, and `SMPA`.
- `*_SUVD_CGC_GATE2` groups extend the gate map for newer/extra domains: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, optional `AVM_0`/`AVM_1`, and optional `SIT_NXT_CMN`/`SIT_NXT_DEC`/`SIT_NXT_ENC`. `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` are shorter seven-field forms.
- Visible `*_SUVD_CGC_CTRL` groups start at `AVM_SUVD_CGC_CTRL` and include full groups through `SAOE_SUVD_CGC_CTRL`, then begin `SCM_SUVD_CGC_CTRL`. These map `*_MODE` bits for SUVD clock-gating mode selection, including codec, MPBE, AV1, AVM, SIT_NXT, FBC clock, and `CDEFE_MODE` domains.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through code that reads, masks, shifts, and writes VCN MMIO registers.

The consuming flow is typically:

1. A VCN 4.0 implementation includes `vcn_4_0_0_offset.h` for register addresses and `vcn_4_0_0_sh_mask.h` for fields.
2. Driver code reads a register through `RREG32_SOC15(...)` or related DPG/indirect helpers.
3. It clears or sets bitfields using these `*_MASK` macros and composes small values with `value << *_SHIFT`.
4. It writes the result back with `WREG32_SOC15(...)`, `WREG32_SOC15_DPG_MODE(...)`, or similar register helpers.

Visible downstream uses in `vcn_v4_0.c` and related VCN 4.0 variants use these macros to enable, disable, or switch hardware/software clock-gating mode for UVD and SUVD domains. For example, top-level `UVD_CGC_CTRL` delay fields are programmed with shift macros, while `UVD_CGC_GATE`, `UVD_SUVD_CGC_GATE`, and `UVD_SUVD_CGC_CTRL` masks are ORed or cleared as groups.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- The constants define the bit layout of VCN clock-gating registers. Consuming code mutates hardware state by applying these constants to MMIO registers.
- `*_GATE` fields represent clock-gate enable/disable state for named UVD/SUVD hardware subblocks and codec-specific pipelines.
- `*_CTRL` fields represent clock-gating mode selection and timing state, including dynamic clock mode and gate/off delay timers.
- The repeated register-family layouts encode an important hardware invariant: many SUVD blocks share identical bit positions, allowing driver code to apply the same field names to different register prefixes.
- The `L` suffix on masks makes them C long integer constants. Consumers generally assign them to 32-bit register temporaries, so the values must remain within the intended 32-bit hardware register layout.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_0_offset.h`, which supplies the `reg...` register address macros. The shift/mask constants are not useful for MMIO access without the matching offsets.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/umsch_mm_v4_0.c` include this header directly.
- VCN 4.0 variant files such as `vcn_v4_0_3.c` and `vcn_v4_0_5.c` use the same macro names for closely related register programming flows.
- Register access depends on AMDGPU SOC15 register helpers (`RREG32_SOC15`, `WREG32_SOC15`, DPG-mode write helpers, and indirect write helpers) and on the generated VCN base/register address definitions.
- Semantic correctness depends on the external ASIC register database or generator that produced this header. This file is a generated hardware contract, not a source of independently validated behavior.

## Risks And Invariants

- Exact bit positions are the primary invariant. Changing any shift or mask can silently program the wrong hardware field and break VCN clock-gating, power behavior, codec blocks, or firmware interaction.
- Macro names are part of the API. Driver code token-references names like `UVD_SUVD_CGC_CTRL__SRE_MODE_MASK`; renaming a field or prefix breaks compilation even if the numeric value stays unchanged.
- The repeated gate layouts are easy to mis-edit. A field copied from one `*_SUVD_CGC_GATE` prefix to another usually looks valid but may target a different hardware register.
- `*_GATE2` groups are not all the same width. Most include AVM and SIT_NXT fields, while MPBE-specific forms in this chunk stop at `CDEFE`; validators must not assume a uniform 12-field layout for every `GATE2` prefix.
- `*_CTRL` groups reserve gaps: visible fields use bits 0-22, then `FBC_PCLK`/`FBC_CCLK` at 28-29 and `CDEFE_MODE` at 30. Automated compaction or sequential-field assumptions would be wrong.
- The requested line range is not a complete standalone header. The include guard closes much later in the 8,937-line file, and line 2276 cuts off inside `SCM_SUVD_CGC_CTRL`.
- Because the file is generated, manual edits are likely to be overwritten by register-header regeneration and should be treated as changes to generated output.

## Unresolved Cross-Chunk References

- The rest of `SCM_SUVD_CGC_CTRL` starts after line 2276, including the remaining shifts and all masks for that group.
- Later chunks contain the rest of the SUVD CGC control groups, additional VCN/UVD register field definitions, JPEG-related clock-gating fields, memory-interface fields, ring-buffer fields, power/status fields, and the closing include guard.
- Absolute register addresses are outside this chunk in `vcn_4_0_0_offset.h` and SOC15 base address tables.
- The actual runtime policies that choose which masks to set or clear are outside this chunk, mostly in VCN/JPEG/UMSCH implementation files.
- Hardware-level meaning of each codec-domain abbreviation (`SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SITE`, `CDEFE`, `MPBE`, and others) is not defined in this header; it must be inferred from AMD IP documentation, generated register specs, or consuming driver code.
