# Chunk Research: chunk_2dc60073591e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 4932-7389

## Scope

This chunk is a middle slice of the generated AMDGPU UMC 6.7.0 shift/mask header. It contains C preprocessor constants for register bitfield positions and masks under the UMC channel prefixes `UMCCH6_1`, `UMCCH7_1`, `UMCCH0_2`, `UMCCH1_2`, `UMCCH2_2`, `UMCCH3_2`, `UMCCH4_2`, and the beginning of `UMCCH5_2`.

The range is data-only header content. It defines no functions, structs, enums, storage objects, or executable statements. It contains 2,156 visible `#define` lines: 1,078 `__SHIFT` constants and 1,078 `_MASK` constants. The range starts inside `UMCCH6_1_PerfMonCtrClk_Hi` and ends inside `UMCCH5_2_PerfMonCtr5_Hi`, so both edge register groups are partial.

## APIs And Data Defined

The API surface is the macro namespace consumed by AMDGPU register helpers. Macro names follow:

- `<register>__<field>__SHIFT` for the bit position.
- `<register>__<field>_MASK` for the raw bit mask.

Visible complete or partial channel sections:

- `UMCCH6_1` lines 4932-5166: tail of the UMC instance 1 channel 6 block. The chunk starts with `PerfMonCtrClk_Hi` overflow/data masks, then defines performance monitor control/counter fields for counters 1-8.
- `UMCCH7_1` lines 5170-5497: complete visible channel decode and performance-monitor block for UMC instance 1 channel 7.
- `UMCCH0_2` through `UMCCH4_2` lines 5501-7152: complete visible channel decode and performance-monitor blocks for UMC instance 2 channels 0-4.
- `UMCCH5_2` lines 7156-7389: beginning of UMC instance 2 channel 5 through the first field of `PerfMonCtr5_Hi`; the rest of that register and later counters continue after this chunk.

The repeated per-channel schema includes:

- `BaseAddrCS0`: chip-select enable and base-address fields.
- `AddrMaskCS01`: address-mask field.
- `AddrSelCS01`: bank-bit and row-bit selector fields.
- `AddrHashBank0` through `AddrHashBank5`: XOR-enable, column-XOR, and row-XOR address hashing fields.
- `EccErrCntSel` and `EccErrCnt`: ECC error count chip-select selector, interrupt bits, enable bit, and count field.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global performance-monitor clock/reset/enable state and clock counter fields.
- `PerfMonCtl1` through `PerfMonCtl8`: performance event select, read/write mask, priority mask, request-size mask, bank select, VC select, subchannel mask, and enable fields.
- `PerfMonCtr*_Lo` and `PerfMonCtr*_Hi`: low/high performance counter data, overflow, threshold-count enable, and threshold-count fields.

Common masks are repeated across instances: 32-bit counter low data uses `0xFFFFFFFFL`, high counter data uses `0x0000FFFFL`, overflow uses `0x00010000L`, threshold enable uses `0x000C0000L`, and threshold count uses `0xFFF00000L`. Address hash fields repeat `XorEnable`, `ColXor`, and `RowXor` at bit positions `0x0`, `0x1`, and `0xe` with masks `0x00000001L`, `0x00003FFEL`, and `0xFFFFC000L`.

## Control Flow

There is no local runtime control flow. The chunk affects control flow indirectly through macro expansion in AMDGPU driver code:

1. A consumer includes `umc_6_7_0_offset.h` and this `umc_6_7_0_sh_mask.h`.
2. Register helpers such as `REG_GET_FIELD` or `REG_SET_FIELD` paste the register and field names into the `__SHIFT` and `_MASK` macro names.
3. The offset header supplies the register address, while this header supplies field extraction/insertion metadata.
4. Runtime code reads or writes MMIO/MCA/UMC state and uses these constants to isolate fields such as ECC error counts, status bits, address hash selectors, or performance counter fields.

In the visible repository consumers, `amdgpu/umc_v6_7.c` and `amdgpu/amdgpu_mca.c` include this header. The most direct currently visible usage is around MCA/UMC status and ECC field extraction; this chunk's channel-specific ECC and performance-monitor fields are available to the same register helper machinery even where this exact slice is not directly named in the searched call sites.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware register layouts for UMC memory-controller channel decode, ECC counting, address hashing, and performance monitoring.

State affected by consumers includes:

- UMC chip-select base and mask decoding through `BaseAddrCS0` and `AddrMaskCS01`.
- Physical-address decode and hashing interpretation through `AddrSelCS01` and `AddrHashBank*` fields.
- ECC error count selection and counter reads through `EccErrCntSel` and `EccErrCnt`.
- Performance monitor clock/global enable/reset state through `PerfMonCtlClk`.
- Per-counter event selection, filters, enable bits, overflow flags, and threshold counters through `PerfMonCtl*` and `PerfMonCtr*`.

The numeric constants are compile-time data, but incorrect values would change runtime behavior because field extraction, field insertion, and MMIO register interpretation would target the wrong bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h` is the matching address/offset header. This chunk only defines bit positions and masks; register addresses and `BASE_IDX` values live there.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c` includes this header for UMC 6.7 RAS/ECC handling and address conversion.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c` includes this header for MCA error classification and reset helpers.
- AMDGPU macro helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `SOC15_REG_OFFSET`, `RREG64_PCIE`, and `WREG64_PCIE` are external to this chunk and provide the actual read/modify/write behavior.
- The complete UMC 6.7.0 register contract depends on neighboring generated UMC register headers and earlier/later chunks of this same file, including MCA status/address field definitions outside this requested range.

## Risks And Invariants

- The primary invariant is exact generated hardware-map fidelity. A one-bit error in a `__SHIFT` or `_MASK` value can silently misread or corrupt hardware register fields.
- Macro spelling is part of the API. Token-pasting helpers require exact register and field names such as `UMCCH0_2_EccErrCntSel__EccErrCntCsSel_MASK`; renaming or changing suffix structure breaks compilation or field access.
- Each field normally has a matching `__SHIFT` and `_MASK` macro. Chunk-local validation must account for boundary splits: `UMCCH6_1_PerfMonCtrClk_Hi__Data__SHIFT` is just before the chunk, while most of `UMCCH5_2_PerfMonCtr5_Hi` is just after it.
- The repeated channel blocks are intentionally near-identical but instance/channel prefixes are not interchangeable. Copying values under the wrong prefix can compile while causing consumers to interpret a different hardware channel.
- Masks use `L`-suffixed constants, including high-bit values such as `0x80000000L`. Consumers should preserve the existing type convention to avoid signedness or width churn in generated headers.
- Address-decode and hash fields are particularly sensitive because they feed memory error address interpretation. Misinterpreting `AddrSelCS01` or `AddrHashBank*` fields can produce wrong physical-address reconstruction for RAS flows.
- Performance monitor fields are regular and repetitive, so automated regeneration or review should check all counters 1-8 as a group and should not assume only counter 1 is meaningful.

## Unresolved Cross-Chunk References

- Lines before 4932 contain the include guard, global earlier UMC channel blocks, and the start of `UMCCH6_1_PerfMonCtrClk_Hi`; this chunk lacks that register's `Data__SHIFT` line.
- Lines after 7389 contain the remainder of `UMCCH5_2_PerfMonCtr5_Hi`, later `UMCCH5_2` performance counters, remaining UMC instance/channel blocks, and the closing include guard.
- The matching offset definitions for visible registers are outside this chunk in `umc_6_7_0_offset.h`; absolute register addresses cannot be reconstructed from this report alone.
- The runtime meaning of some fields, especially performance event IDs, request-size encodings, VC selection, and address-hash policy, depends on hardware documentation or generated register databases not present in this slice.
- Direct usage of this exact channel range is not fully visible from the macros alone because consumers often use base register names, offsets, loops, and helper macros rather than naming every generated channel-specific field.
