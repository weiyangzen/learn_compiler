# Chunk Research: chunk_15df97b2a77c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`
Line range: 2525-2626

## Scope

This chunk is the final slice of the generated AMD UMC 6.7.0 register offset header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or runtime branches are defined here. The range closes the tail of the `UMCCH6_3` performance monitor register block, defines the `UMCCH7_3` decoder and performance monitor offsets, and ends the header guard with `#endif`.

The header starts with `_umc_6_7_0_OFFSET_HEADER`, so all macros in this chunk are exported as compile-time register address tokens for C code that includes `umc/umc_6_7_0_offset.h`.

## APIs And Data Defined

The chunk exposes register offset macros and matching base-index macros:

- `regUMCCH6_3_PerfMonCtr5_Hi_BASE_IDX` through `regUMCCH6_3_PerfMonCtr8_Hi_BASE_IDX` complete the preceding `UMCCH6_3` performance counter block. The visible offsets cover `PerfMonCtl6`, `PerfMonCtr6_Lo/Hi`, `PerfMonCtl7`, `PerfMonCtr7_Lo/Hi`, `PerfMonCtl8`, and `PerfMonCtr8_Lo/Hi`, all with `BASE_IDX` value `1`.
- The `UMCCH7_3` address block is declared by comments as `umc_w_phy_umc3_umcch7_umcchdec` with base address `0x753000`.
- `regUMCCH7_3_BaseAddrCS0`, `AddrMaskCS01`, and `AddrSelCS01` define chip-select address decode registers.
- `regUMCCH7_3_AddrHashBank0` through `AddrHashBank5` define bank address hash registers.
- `regUMCCH7_3_EccErrCntSel` and `regUMCCH7_3_EccErrCnt` define ECC error count select/count register offsets.
- `regUMCCH7_3_PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi` define the clock performance counter.
- `regUMCCH7_3_PerfMonCtl1` through `PerfMonCtl8` and matching `PerfMonCtr*_Lo/Hi` define eight programmable performance monitor counter slots.

All visible `UMCCH7_3` macros use `BASE_IDX` value `1`. Offsets run from decoder/configuration values at `0x180c00` through `0x180c37`, then ECC/performance monitor offsets from `0x180f28` through `0x180f5b`.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in downstream register-access flows:

1. AMDGPU code includes `umc/umc_6_7_0_offset.h` and the companion `umc/umc_6_7_0_sh_mask.h`.
2. Code obtains an MMIO register base with helpers such as `SOC15_REG_OFFSET(UMC, 0, reg...)`.
3. Per-channel code may add a runtime channel/UMC offset, then read or write through helpers such as `RREG32_PCIE`, `WREG32_PCIE`, or `RREG64_PCIE`.
4. Field values are assembled or decoded with mask macros from `umc_6_7_0_sh_mask.h`, for example `UMCCH0_0_EccErrCntSel` field masks in existing UMC v6.7 paths.

Search-visible UMC v6.7 implementation code currently uses canonical `regUMCCH0_0_*` offsets plus `get_umc_v6_7_reg_offset()` to reach each physical UMC/channel instance. That helper maps logical `(umc_inst, ch_inst)` to non-linear register spacing using `adev->umc.channel_offs` and `UMC_V6_7_INST_DIST`.

## State And Data Effects

The chunk has no local mutable state and performs no reads or writes. Its constants describe hardware state that consumers can read or modify:

- Address decode state: base address, mask, select, and bank hashing registers for channel `UMCCH7_3`.
- ECC accounting state: selecting an ECC counter source and reading or resetting the counter.
- Performance monitoring state: enabling/configuring counter control registers and reading low/high counter values, including clock and eight event counters.

The visible companion mask header defines bit layouts for the same `UMCCH7_3` performance monitor names. For `PerfMonCtl*`, fields include event selection, read/write mask, priority mask, request size mask, bank select, VC select, subchannel mask, and enable. For counter high registers, fields include counter data, overflow, threshold count enable, and threshold count.

## Dependencies

- Direct include consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`; both include `umc/umc_6_7_0_offset.h` and `umc/umc_6_7_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h` supplies the matching field shift/mask macros for register names in this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h` supplies UMC topology constants such as `UMC_V6_7_UMC_INSTANCE_NUM`, `UMC_V6_7_CHANNEL_INSTANCE_NUM`, `UMC_V6_7_INST_DIST`, and `UMC_V6_7_PER_CHANNEL_OFFSET`.
- Register access depends on AMDGPU/SOC15 helper infrastructure, especially `SOC15_REG_OFFSET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG*_PCIE`, and `WREG*_PCIE`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These offsets are generated hardware contract data; a wrong value can direct register access to the wrong UMC channel, counter, or decoder register.
- Macro spelling is API. Token-pasting helpers and generated-style code expect exact names like `regUMCCH7_3_PerfMonCtr8_Hi` and the matching `_BASE_IDX` macro.
- The base-index value must stay paired with the offset. Every visible `UMCCH7_3` macro uses `BASE_IDX 1`; changing only one side would misaddress through `SOC15_REG_OFFSET`.
- The chunk starts mid-block. `regUMCCH6_3_PerfMonCtr5_Hi` itself is on line 2524, outside this requested range, while its `_BASE_IDX` is line 2525 inside this chunk.
- Existing implementation code appears to prefer `regUMCCH0_0_*` plus computed offsets rather than direct `regUMCCH7_3_*` references. Direct use of `UMCCH7_3` macros should be checked against the non-linear channel mapping in `get_umc_v6_7_reg_offset()`.
- Because this is an offset header, field semantics are incomplete without the matching sh/mask header. Offset-only edits can compile while silently disagreeing with mask-level assumptions.

## Unresolved Cross-Chunk References

- Lines before 2525 define the start and earlier entries of the `UMCCH6_3` block, including `PerfMonCtl1` through `PerfMonCtr5_Hi`.
- Earlier chunks define `UMCCH7_3` sibling blocks and all other UMC/channel instances; this chunk alone cannot prove the full 4-by-8 UMC instance layout is complete.
- The matching `UMCCH7_3_*` field masks are in `umc_6_7_0_sh_mask.h`, not this offset header.
- Runtime logic that interprets address decode, ECC count, and performance monitor registers lives outside this chunk, mainly in `umc_v6_7.c` and common AMDGPU register helper code.
- The closing `#endif` is visible, but the opening guard and license/header metadata are outside the requested line range.
