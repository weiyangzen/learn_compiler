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
