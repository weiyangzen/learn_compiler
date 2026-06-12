# Chunk Research: chunk_3f465d4722a9_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 1-2468

## Scope And Purpose

This chunk is the opening portion of an AMDGPU ASIC register shift/mask header for UMC 6.7.0. It does not define executable code; it exports preprocessor constants used by other driver code to pack, extract, test, and update hardware register fields. The visible content consists of the license block, include guard, one MCA status/address block, and repeated UMC channel decode/performance-monitor field definitions.

The exported API surface is entirely macro based. Each register field has a `__SHIFT` macro giving the bit offset and a matching `__MASK` macro giving the field mask. Callers are expected to combine these definitions with register addresses from companion `*_offset.h` headers and with helper macros from the AMDGPU register-access layer.

## Visible Blocks And APIs

- Lines 1-24 contain the AMD copyright/MIT-style permission text and the include guard `_umc_6_7_0_SH_MASK_HEADER`.
- Lines 27-85 define `umc_w_phy_umc0_mca_ip_umc0_mca_map` fields for `MCA_UMC_UMC0_MCUMC_STATUST0` and `MCA_UMC_UMC0_MCUMC_ADDRT0`.
- Lines 88-447 define the channel decode/performance monitor fields for `umc_w_phy_umc0_umcch0_umcchdec`, exposed with the `UMCCH0_0_*` macro prefix.
- Lines 448-807 repeat the same full channel schema for `UMCCH1_0_*`.
- Lines 808-1167 repeat the same full channel schema for `UMCCH2_0_*`.
- Lines 1168-1527 repeat the same full channel schema for `UMCCH3_0_*`.
- Lines 1528-1858 define `UMCCH4_0_*`, but the visible channel 4 schema starts with address decode/hash fields, then `EccErrCntSel`, `EccErrCnt`, and performance-monitor fields; it does not include `UMC_CONFIG`, `EccCtrl`, or `UmcLocalCap` within this chunk.
- Lines 1859-2189 define `UMCCH5_0_*` with the same reduced schema as channel 4 in this chunk.
- Lines 2190-2468 begin `UMCCH6_0_*` and continue through `UMCCH6_0_PerfMonCtr7_Hi`; this channel is incomplete at the chunk boundary.

The MCA status macros expose 64-bit machine-check status fields such as `ErrorCode`, `ErrorCodeExt`, `AddrLsb`, `ErrCoreId`, `Scrub`, `Poison`, `Deferred`, `UECC`, `CECC`, `Transparent`, `SyndV`, `TCC`, `ErrCoreIdVal`, `PCC`, `AddrV`, `MiscV`, `En`, `UC`, `Overflow`, and `Val`. The address register exports `ErrorAddr` and a high-byte `Reserved` field.

The repeated UMC channel macros expose address-decoder and monitor registers:

- `BaseAddrCS0`: chip-select enable and base address.
- `AddrMaskCS01`: chip-select address mask.
- `AddrSelCS01`: bank-bit and row-bit selection.
- `AddrHashBank0` through `AddrHashBank5`: XOR enable plus column/row hash masks.
- `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`: visible for channels 0-3 only in this chunk.
- `EccErrCntSel` and `EccErrCnt`: ECC counter selection/interrupt/count controls.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global monitor control and clock counter fields.
- `PerfMonCtl1` through `PerfMonCtl8`: event selection and filters such as read/write mask, priority mask, request size, bank select, virtual channel select, subchannel mask, and enable.
- `PerfMonCtrN_Lo` and `PerfMonCtrN_Hi`: low/high counter data, overflow, threshold-count enable, and threshold-count fields.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is limited to the include guard, which prevents duplicate macro definitions when the header is included more than once.

Semantically, downstream control flow appears in consumers that read/write UMC registers. Those consumers will typically:

1. Read a 32-bit or 64-bit register value from a hardware register address.
2. Apply a `*_MASK` macro to isolate a field.
3. Shift by the corresponding `*_SHIFT` macro to decode the value, or shift and mask a new value before writing.

This header is therefore a dependency for bitfield interpretation, not an owner of the hardware access sequence.

## State And Data Model

The chunk encodes a static data model for UMC 6.7.0 register layouts. The state represented is hardware state, not C storage:

- MCA machine-check status state is represented by 64-bit masks ending in `L`, including high-bit masks such as `0x8000000000000000L`.
- Channel address-decode state maps chip-select enable/base, address mask, bank-bit selection, row selection, and address hash XOR fields.
- ECC state covers enable/fatal/poison controls for channels 0-3 and ECC error counter selection/count fields for all complete channels visible in the chunk.
- Performance state covers global monitor enable/reset/clocking and per-counter event/filter/threshold/overflow/data fields.

The repeated channel prefixes are part of the API contract. Code that forms macro names from a channel index cannot do so dynamically in C; it must use explicit macro names or generated tables elsewhere.

## Dependencies And Integration Points

This header depends only on the C preprocessor and integer literal semantics. It has no includes and no direct symbol references to other files.

Practical integration is with nearby generated AMDGPU ASIC register headers under `drivers/gpu/drm/amd/include/asic_reg/umc/`, especially companion headers that provide register offsets or base addresses. Consumers in UMC, memory-error handling, RAS, and performance-monitor code are expected to include this header or a larger ASIC include umbrella to access these bitfield definitions.

The suffix and naming convention are important:

- `*_SH_MASK_HEADER` include guard identifies the file as a shift/mask header.
- `MCA_UMC_UMC0_*` names are for the MCA map.
- `UMCCH<n>_0_*` names identify UMC channel decode blocks for UMC instance 0.
- `__SHIFT` values are bit offsets; `__MASK` values are already shifted masks.

## Risks And Edge Cases

- The masks use `L` suffixes, including 64-bit constants in the MCA block. On architectures where `long` is 32-bit this can be fragile, but the Linux kernel targets and compiler behavior for these generated AMD headers normally make such constants usable in context. Consumers should still avoid narrowing these masks into 32-bit temporaries for MCA status fields.
- Channels 0-3 include `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`; channels 4-6 in this chunk do not show those macros. This may reflect real hardware layout differences, omitted generated registers, or definitions appearing outside the current line range. Consumers must not assume every `UMCCH<n>_0` prefix has the same register set without checking the full file.
- The chunk is highly repetitive generated data. Manual edits are error-prone because one incorrect mask/shift can silently corrupt hardware decoding.
- Some fields are named reserved (`RESERV*`, `Reserved`). Consumers should avoid treating those as stable public control fields even though masks exist.
- The chunk boundary cuts through the `UMCCH6_0` block. Any report or merged analysis must avoid treating channel 6 as complete based only on this chunk.

## Unresolved Cross-Chunk References

- The include guard opened at line 23 is not closed in this chunk; the closing `#endif` must appear in a later chunk.
- `UMCCH6_0_PerfMonCtl7` and `UMCCH6_0_PerfMonCtr7_Hi` are visible at the end of the chunk, but the likely continuation of channel 6, including the rest of counter 7, counter 8, and any following channel blocks, is outside this range.
- The full source file has more than this chunk's 2,468 lines, so later chunks are needed to determine whether channels beyond 6 are present and whether the reduced channel schema for channels 4+ continues consistently.
- This file supplies only bitfield shifts/masks. The actual register addresses, access helpers, and semantic users are external to this chunk and must be researched in companion headers and driver source.
