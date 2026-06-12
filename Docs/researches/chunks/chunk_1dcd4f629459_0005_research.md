# Chunk Research: chunk_1dcd4f629459_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 9851-10796

## Scope

This chunk is the tail slice of the generated AMD UMC 6.7.0 shift/mask register-field header. It contains only C preprocessor constants for hardware register bitfields; it defines no functions, structs, enums, runtime data, or executable control flow.

The range starts in the `UMCCH5_3_AddrHashBank3` group after its shift definitions, continues through the remainder of the `UMCCH5_3` channel-decoder fields, then covers complete generated channel-decoder blocks for `UMCCH6_3` and `UMCCH7_3`. It ends at the file's closing `#endif`. The visible range has 830 `#define` lines: 414 shift constants and 416 mask constants. The shift/mask count mismatch comes from the chunk starting inside `UMCCH5_3_AddrHashBank3`, where only masks are visible.

## APIs And Data Defined

The public API surface is macro-only. Each field uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; consumers pass register and field tokens to helper macros such as `REG_GET_FIELD` or `REG_SET_FIELD`, which paste those tokens into the constants defined here.

Visible register-field families:

- `UMCCH5_3_AddrHashBank3` fragment plus complete `UMCCH5_3_AddrHashBank4` and `UMCCH5_3_AddrHashBank5`: address-hash configuration fields `XorEnable`, `ColXor`, and `RowXor`.
- Complete `UMCCH6_3` and `UMCCH7_3` channel-decoder address fields: `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, and `AddrHashBank0` through `AddrHashBank5`.
- `EccErrCntSel` for channels 5, 6, and 7: chip-select selection, ECC error interrupt state/type bits, and error-count enable.
- `EccErrCnt` for channels 5, 6, and 7: 16-bit ECC error counter extraction.
- `PerfMonCtlClk` for channels 5, 6, and 7: global reset mask, clock gate, global reset, global monitor enable, number of counters, and counter clock enable fields.
- `PerfMonCtrClk_Lo` and `PerfMonCtrClk_Hi`: low 32-bit clock counter data, high 16-bit data, and overflow bit.
- `PerfMonCtl1` through `PerfMonCtl8` for channels 5, 6, and 7: event select, read/write mask, priority mask, request-size mask, bank select, VC select, subchannel mask, and enable fields.
- `PerfMonCtr1_Lo` through `PerfMonCtr8_Lo`: 32-bit low data words for each performance counter.
- `PerfMonCtr1_Hi` through `PerfMonCtr8_Hi`: high 16-bit data, overflow, threshold-count enable, and threshold-count fields for each performance counter.

The complete `UMCCH6_3` block is marked by `addressBlock: umc_w_phy_umc3_umcch6_umcchdec`; the complete `UMCCH7_3` block is marked by `addressBlock: umc_w_phy_umc3_umcch7_umcchdec`. The visible `UMCCH5_3` lines belong to the preceding `umc_w_phy_umc3_umcch5_umcchdec` address block, whose block comment starts before this range.

## Control Flow

There is no direct runtime control flow in this header slice. Its constants influence execution only when included by AMDGPU code that reads or writes UMC registers:

1. UMC code includes `umc_6_7_0_offset.h` for register addresses and this `umc_6_7_0_sh_mask.h` file for field positions.
2. Register helper macros compute an MMIO address from a `regUMCCH*_3_*` offset macro or from a base register plus a per-channel offset.
3. Field helper macros use this chunk's `__SHIFT` and `_MASK` constants to insert or extract bitfield values.
4. The resulting MMIO access configures address hashing, selects and reads ECC counters, enables or resets performance monitoring, or decodes counter/status fields.

The direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c`. The visible runtime code mostly uses the `UMCCH0_0` field names with computed per-channel offsets, so this chunk's `UMCCH5_3` through `UMCCH7_3` aliases may be used by token-pasted generated paths, diagnostics, future consumers, or as complete generated metadata rather than by the current loop body directly.

## State And Data Effects

The chunk itself has no storage and mutates no state. It is compile-time metadata for hardware state.

Consumer reads and writes can affect or observe:

- UMC channel address decoding and hashing state through base-address, address-mask, address-select, and address-hash-bank fields.
- ECC reporting state through `EccErrCntSel` and `EccErrCnt`; writes can select a chip-select counter and enable counting, while reads extract the 16-bit count.
- UMC performance-monitor control state through clock gating, global reset, global monitor enable, per-counter enable, and event/filter selection fields.
- Performance-monitor counter state through low/high data words, overflow bits, threshold-count enable fields, and threshold-count values.

Most field groups repeat with identical bit layouts across channels 5, 6, and 7. The register address, not the field mask, distinguishes the physical channel instance.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`. This chunk supplies bit positions only; the offset header supplies `regUMCCH5_3_*`, `regUMCCH6_3_*`, and `regUMCCH7_3_*` MMIO offsets and `_BASE_IDX` macros.
- The visible paired offset blocks place `UMCCH5_3` at base address `0x751000`, `UMCCH6_3` at `0x752000`, and `UMCCH7_3` at `0x753000`, with register offsets such as `regUMCCH6_3_EccErrCntSel` and `regUMCCH7_3_PerfMonCtl8`.
- Runtime access depends on AMDGPU register helper macros and functions outside this chunk, including `SOC15_REG_OFFSET`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG64_PCIE`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- `umc_v6_7.c` computes per-channel register offsets using `adev->umc.channel_offs`, `UMC_V6_7_INST_DIST`, UMC instance count, and channel instance count. That mapping is related to, but not fully represented by, the generated instance-specific names in this chunk.
- Hardware meanings beyond field names, such as allowed perfmon event IDs, read/write side effects, reset values, and reserved encodings, require the generated register database or ASIC documentation.

## Risks And Invariants

- Numeric masks and shifts are hardware ABI data. A one-bit change can silently program the wrong UMC field while preserving successful compilation.
- Shift and mask pairs must remain consistent. For example, `AddrHashBank*` uses bit 0 for `XorEnable`, bits 1-13 for `ColXor`, and bits 14-31 for `RowXor`; perfmon control fields pack several filters and the enable bit into one 32-bit register.
- Macro spelling is part of the API because helper macros often paste register and field tokens. Renaming `UMCCH7_3_PerfMonCtl8__SubChanMask_MASK` or similar constants breaks consumers even if the numeric value is unchanged.
- Repeated channel layouts are intentional. Copying a mask from one channel to another is safe only when the generator's repeated layout is authoritative; copying offset values would not be safe because each channel has a different address block.
- ECC counter fields are stateful hardware controls. Incorrect `EccErrCntCsSel` or `EccErrCntEn` handling can count the wrong chip select, miss errors, or report misleading RAS data.
- Performance-monitor fields include reset, clock gate, enable, overflow, and threshold-related bits. Treating those as passive status fields can reset counters, stop counting, or clear/alter diagnostic state depending on hardware semantics.
- Chunk-local validation must account for the boundary: `UMCCH5_3_AddrHashBank3` is incomplete in this range, while `UMCCH6_3` and `UMCCH7_3` are complete.

## Unresolved Cross-Chunk References

- Lines before 9851 contain the start of the `UMCCH5_3` address block, including `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank2`, and the missing shift definitions for `UMCCH5_3_AddrHashBank3`.
- Earlier chunks in the same file define `UMCCH0_0` fields that current `umc_v6_7.c` visibly uses with computed channel offsets; the relationship between those loop-based accesses and the explicit `UMCCH5_3` through `UMCCH7_3` aliases is not fully resolved from this chunk alone.
- The matching `umc_6_7_0_offset.h` file is required to resolve concrete MMIO addresses and base indices for every register named here.
- Runtime policy for ECC error counting, reset, RAS reporting, channel hashing, and channel-index remapping is outside this header and mostly lives in `umc_v6_7.c`, `amdgpu_mca.c`, and UMC/RAS helper code.
- Perfmon event encodings, counter threshold behavior, overflow clear semantics, and access types are not documented in this generated shift/mask slice.
