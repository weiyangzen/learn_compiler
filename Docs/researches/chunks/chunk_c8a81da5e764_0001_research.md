# Chunk Research: chunk_c8a81da5e764_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 1-2275

## Scope

This chunk covers the opening of the generated AMD VCN 5.0.0 register shift/mask header. It contains the MIT-style AMD copyright/license block, the `_vcn_5_0_0_SH_MASK_HEADER` include guard, and the beginning of the `uvd_uvddec` address block.

The functional content is a sequence of C preprocessor constants for UVD/VCN clock-gating and top-control register bitfields. Each register group is introduced by a `//REGISTER_NAME` comment and then provides `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. The chunk ends inside the `SMP_SUVD_CGC_CTRL` group after `SMP_SUVD_CGC_CTRL__SITE_MODE__SHIFT`.

## APIs and Entry Points

This header exposes macro APIs only; it declares no functions, structs, enums, or variables.

The macros are intended to be consumed by AMDGPU/DRM driver code that reads, writes, masks, shifts, or composes register bitfields. Visible macro families include:

- Header guard: `_vcn_5_0_0_SH_MASK_HEADER`.
- Top-level UVD control: `UVD_TOP_CTRL__STANDARD*` and `UVD_TOP_CTRL__STD_VERSION*`.
- Main UVD clock-gating masks and modes: `UVD_CGC_GATE__*` and `UVD_CGC_CTRL__*`.
- SUVD clock-gating register families: `AVM_`, `EFC_`, `ENT_`, `IME_`, `PPU_`, `SAOE_`, `SCM_`, `SDB_`, `SIT0_NXT_`, `SIT1_NXT_`, `SIT2_NXT_`, `SIT_`, `SMPA_`, `SMP_`, `SRE_`, and `UVD_SUVD_CGC_GATE__*`.
- Secondary SUVD gate register families ending in `CGC_GATE2`, covering fields such as `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, and `SIT_NXT_*`.
- SUVD clock-gating control register families ending in `CGC_CTRL`, from `AVM_SUVD_CGC_CTRL` through the start of `SMP_SUVD_CGC_CTRL`.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor expands these constants at compile time.

The implied usage flow is external driver code selecting a register macro prefix, applying a `*_MASK` to isolate or clear a bitfield, and applying the corresponding `*_SHIFT` to pack or unpack the field value. Register comments provide grouping, while the generated names encode the register and field relationship.

The definitions follow three repeated layouts:

- `UVD_TOP_CTRL` has a small two-field layout for standard and version bits.
- `*_CGC_GATE` groups describe per-subblock clock-gate enable bits for codec/VCN blocks and codec-specific blocks such as H.264, HEVC, VP9, AV1, FBC, and SMPA.
- `*_CGC_CTRL` groups describe clock-gating mode bits for the same or related blocks, with gaps for high-bit fields such as `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.

## State

The chunk defines symbolic register state descriptions, not live program state. The hardware state represented by these constants is external MMIO/register state in the VCN/UVD block.

Important state categories represented by the macros include:

- UVD top control fields: `STANDARD` and `STD_VERSION`.
- Main UVD clock-gating fields: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_*`, `IDCT`, `MPRD`, `MPC`, `LBSI`, `LRBBM`, `UDEC_*`, `WCB`, `VCPU`, `MMSCH`, `LCM*`, `MIF`, `VREG`, `PE`, and `PPU`.
- SUVD gate state for codec and pipeline blocks: `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, codec-specific H.264/HEVC/VP9/AV1 variants, scaler/control blocks, `ENT`, `IME`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, `SCM_AV1`, and `SMPA`.
- Extended SUVD gate state in `*_CGC_GATE2`: AV1 encode/decode helpers, `MPBE*`, `MPC1`, `CDEFE`, AVM lanes, and next-generation SIT common/decode/encode blocks.
- SUVD control mode state in `*_CGC_CTRL`: per-block mode bits that likely control dynamic/static gating behavior for the corresponding hardware subblocks.

## Dependencies

This header has no `#include` dependencies in the visible range. It depends on consumers including it together with address/register offset headers for the same ASIC generation, because this file supplies only field shifts and masks, not register addresses.

The naming convention ties this file to AMDGPU VCN 5.0.0 register headers under `drivers/gpu/drm/amd/include/asic_reg/vcn/`. External code is expected to use Linux/AMDGPU register helper macros or raw bit operations with these constants.

The constants use `L`-suffixed hexadecimal literals. Consumers should treat them as register-width bit masks and avoid relying on signed arithmetic semantics for the high bit, especially values like `0x80000000L` in 32-bit fields.

## Risks and Edge Cases

The file appears generated and highly repetitive. Manual edits would be risky because corresponding `*_SHIFT` and `*_MASK` pairs must stay consistent and many register families intentionally share identical field layouts.

Some bit positions are intentionally sparse. For example, `UVD_CGC_GATE` skips bit `0x13`, `UVD_CGC_CTRL` skips bit `0x1e`, and `*_CGC_CTRL` groups jump from low mode fields to `FBC_PCLK` at shift `0x1c`, `FBC_CCLK` at `0x1d`, and `CDEFE_MODE` at `0x1e`. Consumers must preserve masks rather than assume contiguous field ranges.

Many families have identical field names but different register prefixes. Accidental use of a mask from one register family with another register address may compile cleanly and still program the wrong hardware field.

The `0x80000000L` masks in the `*_CGC_GATE` groups can be signed-negative on ABIs where `long` is 32 bits. Linux kernel builds generally handle such constants, but downstream tools or parsers should normalize them as unsigned 32-bit bit patterns.

The chunk boundary cuts through `SMP_SUVD_CGC_CTRL`, so this report cannot confirm the full shift/mask pair set for that register.

## Unresolved Cross-Chunk References

Lines after 2275 are required to complete `SMP_SUVD_CGC_CTRL`; this chunk only includes its shifts through `SITE_MODE`.

Subsequent chunks contain additional `*_CGC_CTRL` families, status/interrupt/register-ring-buffer fields, VCPU/LMI/JPEG/UMSCH/MES register fields, the closing address blocks, and the final include-guard `#endif`.

Register address definitions are not in this chunk. To map these masks to actual MMIO offsets, cross-reference companion VCN 5.0.0 register offset headers.

Consumer code that programs clock gating is outside this file. The operational meaning of gate bits, mode bits, reset ordering, and hardware sequencing must be resolved from AMDGPU VCN implementation files and hardware documentation.
