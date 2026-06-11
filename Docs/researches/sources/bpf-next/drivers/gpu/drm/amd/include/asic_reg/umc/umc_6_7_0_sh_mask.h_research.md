# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h/chunk-81ccf271dc79-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h/chunk-81ccf271dc79-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h/chunk-81ccf271dc79-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h/chunk-81ccf271dc79-00004-of-00005_research.md` |
| 5 | 1048576-1149712 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h/chunk-81ccf271dc79-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-81ccf271dc79-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is the beginning of an AMDGPU ASIC register bitfield mask header for UMC 6.7.0. It contains only preprocessor definitions: `__SHIFT` and `_MASK` constants for fields inside UMC/MCA, memory-channel decoder, ECC, and performance-monitor registers. There are no functions, structs, includes, or runtime logic in the visible portion.

Important symbols are grouped by hardware `addressBlock` comments. The visible MCA block defines 64-bit fields for `MCA_UMC_UMC0_MCUMC_STATUST0`, including error code, address-valid, misc-valid, enable, uncorrected/corrected ECC, poison, overflow, and valid bits, plus `MCA_UMC_UMC0_MCUMC_ADDRT0__ErrorAddr_MASK`. The UMC channel decoder blocks define repeated channel-specific macros for `UMCCH0_0` through the start of `UMCCH6_0`: chip-select base/mask registers, address-bank selection, bank hash XOR fields, DRAM config fields, ECC control/counter fields, and performance monitor control/counter fields. Channels 0-3 visibly include `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`; channels 4-6 in this chunk show address/hash, ECC counter, and perf-monitor fields, with the chunk ending mid-definition at `UMCCH6_0_PerfMonCtl7__SubChanMask__SHIFT`.

Dependencies are purely C preprocessor-level. This header depends on consumers knowing the register addresses from companion offset/header files; this file only describes bit positions and masks. The constants use `L` suffixes, including masks above 32 bits for MCA registers, so consuming code must use appropriately wide integer types when reading or composing 64-bit register values.

Its integration role is low-level hardware access support for the AMD DRM driver. Driver code can combine these masks and shifts to extract or program UMC error status, ECC behavior, address mapping, and performance-monitor counters for a specific ASIC generation. The naming convention encodes register, field, and channel, making it suitable for generated register-access code and manual bit manipulation.

Risks are mostly correctness and maintenance risks typical of generated hardware headers. A wrong mask or shift directly misdecodes hardware state. Reserved-field masks are exposed, but callers should avoid writing reserved bits unless the hardware spec explicitly requires it. The repeated channel blocks are highly copy-paste-like, so channel suffix mismatches would be hard to spot in review. Because this is a partial chunk, no conclusion should be drawn about later channels, closing include guards, or whether omitted fields appear later in the file.

Study notes: treat this as a hardware layout reference, not behavior. Read each macro pair as `value = (reg & MASK) >> SHIFT`. Compare similarly named fields across channels to understand which UMC channel blocks are structurally identical. For MCA status analysis, focus first on `Val`, `Overflow`, `UC`, `CECC`, `UECC`, `Deferred`, `Poison`, `AddrV`, and `MiscV`, since those fields determine whether an error record is meaningful and how severe it is.

### Chunk 2: `chunk-81ccf271dc79-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is a macro-only hardware register bitfield header for AMD UMC 6.7.0 register programming. It defines `__SHIFT` and `_MASK` constants for UMC channel decode and performance-monitor registers. The excerpt starts mid-definition for `UMCCH6_0_PerfMonCtl7` and ends truncated at `UMCCH6_1_PerfMonCtrClk_Hi__`, so it is only a partial view of the file.

Important visible register groups repeat per channel/block: `UMCCH7_0` for `umc0` channel 7, then `UMCCH0_1` through partial `UMCCH6_1` for `umc1` channels 0-6. Each channel exposes address decode fields such as `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank5`, ECC counters via `EccErrCntSel` / `EccErrCnt`, and performance monitoring via `PerfMonCtlClk`, `PerfMonCtrClk_Lo/Hi`, and `PerfMonCtl1` through `PerfMonCtl8` with matching counter low/high registers.

Key bitfield patterns are consistent across channels. `BaseAddrCS0` uses bit 0 for `CSEnable` and bits 1-31 for `BaseAddr`. `AddrSelCS01` maps multiple bank-bit selectors plus `RowLo` and `RowHi`. Address hash registers expose `XorEnable`, `ColXor`, and `RowXor`. ECC selection exposes `EccErrCntCsSel`, `EccErrInt`, and `EccErrCntEn`; the count itself is a 16-bit `EccErrCnt`.

Performance monitor control fields include `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, `SubChanMask`, and `Enable`. Counter low registers expose full 32-bit `Data`; counter high registers expose lower 16-bit `Data`, `Overflow`, and for numbered counters also `ThreshCntEn` and `ThreshCnt`. `PerfMonCtlClk` provides global monitor controls: reset mask, clock gate, global reset, global monitor enable, number of counters, and counter clock enable.

There are no functions, types, includes, or executable logic in this chunk. Its dependency surface is the C preprocessor and whatever driver code includes this header to compose or decode MMIO register values. The integration role is hardware/ABI-sensitive: these constants are the contract between AMD DRM UMC driver code and the ASIC register layout.

Risks are mostly correctness and maintenance risks. Any wrong mask or shift silently writes the wrong hardware bits. The repeated channel pattern is easy to mechanically edit incorrectly, and the chunk boundaries show that consumers must rely on the complete header, not this fragment. The `L` suffix on masks such as `0x80000000L` should be handled carefully in call sites, especially with signedness and 32-bit assumptions.

Study notes: read these macros as generated register-schema data, not hand-authored algorithmic code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; use the shift with the mask when packing fields, and use the mask before shifting when extracting fields. The repeated structure across `UMCCHx_y` is useful for comparing channels and spotting anomalies.

### Chunk 3: `chunk-81ccf271dc79-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU UMC 6.7.0 register bitfield header. It defines C preprocessor `*_SHIFT` and `*_MASK` constants for memory-controller channel decode, ECC counter, and performance-monitor registers. The view is partial: it starts mid-definition around `UMCCH6_1_PerfMonCtrClk_Hi` and ends mid-definition in `UMCCH5_2_PerfMonCtr5_Lo`.

Important visible symbol families:

- `UMCCH7_1_*`, `UMCCH0_2_*` through partial `UMCCH5_2_*`: per-channel/per-UMC register field definitions.
- `BaseAddrCS0`: chip-select enable and base address fields.
- `AddrMaskCS01`: address mask field.
- `AddrSelCS01`: bank-bit and row-bit selection fields.
- `AddrHashBank0` through `AddrHashBank5`: XOR enable, column XOR, and row XOR masks for bank hashing.
- `EccErrCntSel` / `EccErrCnt`: ECC error counter chip-select selection, interrupt type, enable, and count fields.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, `PerfMonCtrClk_Hi`: global performance monitor clock/reset/enable/counter fields.
- `PerfMonCtl1` through `PerfMonCtl8`: event selection, read/write mask, priority, request size, bank, VC, subchannel, and enable fields.
- `PerfMonCtrN_Lo` / `PerfMonCtrN_Hi`: counter data, overflow, threshold-count enable, and threshold-count fields.

Dependencies are purely preprocessor-level in the visible code: there are no includes, types, functions, or runtime logic in this chunk. Consumers must combine these constants with register read/write helpers elsewhere. The constants encode hardware ABI details, so their exact names, bit positions, and masks matter more than ordinary source-level structure.

Integration role: this header provides the bit layout for AMD UMC channel decode and monitoring registers. Driver code can use the `__SHIFT` values to position field values and the `__MASK` values to isolate or update specific register fields. The repeated naming pattern maps the same register layout across UMC instances/channels, for example `UMCCH7_1_*` and `UMCCH0_2_*`.

Risks and gotchas:

- The chunk boundaries make the first and last lines incomplete; do not treat those as standalone syntax issues without the full file.
- Any wrong mask or shift would directly misprogram hardware registers or misdecode hardware state.
- The repetition is mechanically regular, so copy/paste or generator mistakes can be hard to spot by review alone.
- Masks use `L` suffixes; consumers should be careful about width/sign behavior when combining with wider integer types.
- Counter high registers expose overflow and threshold fields, so readers must not assume `*_Hi__Data_MASK` represents a full upper 32 bits.

Study notes: focus on recognizing the naming convention: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the occupied bits. The visible register groups repeat almost identically per channel, which suggests tooling or tables should handle them uniformly rather than open-coding per-channel logic.

### Chunk 4: `chunk-81ccf271dc79-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for UMC 6.7.0 memory-controller channel decode/performance-monitor registers. It contains only preprocessor `#define`s: field shift constants and masks for UMC channel instances, with no functions, types, includes, or executable logic visible.

Important symbol patterns:

- `UMCCH{channel}_{umc}_BaseAddrCS0__*`: chip-select enable and base-address fields.
- `UMCCH{channel}_{umc}_AddrMaskCS01__AddrMask`: address mask field.
- `UMCCH{channel}_{umc}_AddrSelCS01__BankBit0..4`, `RowLo`, `RowHi`: address-to-bank/row bit selection fields.
- `UMCCH{channel}_{umc}_AddrHashBank0..5__*`: XOR hash controls with `XorEnable`, `ColXor`, and `RowXor`.
- `UMCCH{channel}_{umc}_EccErrCntSel__*` and `EccErrCnt__EccErrCnt`: ECC error counter selection, interrupt state/control bits, enable, and 16-bit counter mask.
- `UMCCH{channel}_{umc}_PerfMonCtlClk__*`: global performance monitor reset mask, clock gate, global reset/enable, number of counters, and counter clock enable.
- `UMCCH{channel}_{umc}_PerfMonCtl1..8__*`: per-counter event selection and filters: read/write mask, priority mask, request size, bank select, VC select, subchannel mask, and enable.
- `UMCCH{channel}_{umc}_PerfMonCtr{N}_Lo/Hi__*`: 48-bit-ish counter split across low 32-bit data and high 16-bit data, with high-register overflow and threshold-count fields.

The visible address blocks cover the tail of `UMCCH5_2`, full repeated blocks for `UMCCH6_2` and `UMCCH7_2`, then `UMCCH0_3` through most of `UMCCH5_3` before the chunk cuts off mid-symbol. The repeated naming indicates UMC instance suffixes such as `_2` and `_3`, each with multiple memory channels.

Dependencies are implicit: driver code that reads/writes MMIO registers can include this header and combine these masks/shifts with register offsets from companion headers. The `L` suffix on masks makes constants C long literals, which is typical for kernel register macros but requires care if used in narrower or signed contexts.

Integration role: this file is ABI/hardware-interface relevant. These constants encode exact bit positions for AMD UMC registers; changing them changes how the driver programs memory address decode, ECC accounting, and performance monitoring hardware.

Risks and study notes:

- This chunk is partial: it starts mid-definition and ends mid-`UMCCH5_3_AddrHashBank3` block, so completeness cannot be checked here.
- The macros are highly repetitive; copy-generation errors would be hard to spot manually and could silently target the wrong channel/UMC instance.
- Consumers must apply both mask and shift consistently. Mask values show field widths directly, for example `EventSelect` is 8 bits, `Enable` is bit 31, `EccErrCnt` is 16 bits, and `BaseAddr`/`AddrMask` exclude bit 0.
- `PerfMonCtlClk__NumCounters_MASK` spans bits 26-29; code using it should not assume a fixed counter count without reading/decoding this field.
- The ECC and performance-monitor fields are duplicated per channel, so higher-level code likely needs table-driven channel iteration to avoid brittle per-channel special cases.

### Chunk 5: `chunk-81ccf271dc79-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is the tail of an AMDGPU ASIC register shift/mask header for UMC 6.7.0. It defines preprocessor constants for bitfield positions and masks used when reading or programming Unified Memory Controller channel decode, ECC error counter, and performance monitor registers.

Important visible symbols are all `#define` register-field helpers. The chunk covers the end of `UMCCH5_3`, then full-looking repeated blocks for `UMCCH6_3` and `UMCCH7_3` under address blocks `umc_w_phy_umc3_umcch6_umcchdec` and `umc_w_phy_umc3_umcch7_umcchdec`. Register groups include `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank5`, `EccErrCntSel`, `EccErrCnt`, `PerfMonCtlClk`, `PerfMonCtrClk_{Lo,Hi}`, and `PerfMonCtl1` through `PerfMonCtl8` with matching counter low/high registers.

The constants encode hardware layout, not executable logic. Naming follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the field mask. Examples include chip-select enable/base address fields, address hash XOR controls, ECC counter select/enable/interrupt fields, and performance-monitor event selection, masks, counter enable, overflow, and threshold fields.

Dependencies are implicit C preprocessor use by AMDGPU driver code that includes this header alongside matching register-offset headers. The file itself has no functions, types, includes, or runtime dependencies in this visible chunk. Its integration role is ABI/binary-tooling relevant because these masks must match the GPU hardware register specification exactly; consumers likely combine them with MMIO read/write helpers to extract or set fields.

Risks are mostly correctness and maintenance risks. A wrong shift or mask can silently program the wrong hardware bits, misread ECC/performance counters, or corrupt memory-channel address decode behavior. The repeated channel blocks are highly regular, which makes copy/paste generation likely; that reduces design complexity but increases the chance of systematic duplicated mistakes. The chunk starts mid-definition context and ends with `#endif`, so include guards and earlier channel/register definitions are not visible here.

Study notes: treat this file as generated or hardware-spec-derived data. When using these macros, prefer existing field helper macros in the driver if available rather than open-coding shifts and masks. Compare channel blocks carefully when debugging UMC behavior: `UMCCH6_3` and `UMCCH7_3` share the same visible field layouts, and perf counter control registers `1..8` repeat the same field schema.
