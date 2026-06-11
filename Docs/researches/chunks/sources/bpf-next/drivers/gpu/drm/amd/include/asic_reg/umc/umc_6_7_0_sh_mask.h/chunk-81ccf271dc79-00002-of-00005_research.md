## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`

This chunk is a macro-only hardware register bitfield header for AMD UMC 6.7.0 register programming. It defines `__SHIFT` and `_MASK` constants for UMC channel decode and performance-monitor registers. The excerpt starts mid-definition for `UMCCH6_0_PerfMonCtl7` and ends truncated at `UMCCH6_1_PerfMonCtrClk_Hi__`, so it is only a partial view of the file.

Important visible register groups repeat per channel/block: `UMCCH7_0` for `umc0` channel 7, then `UMCCH0_1` through partial `UMCCH6_1` for `umc1` channels 0-6. Each channel exposes address decode fields such as `BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`, `AddrHashBank0` through `AddrHashBank5`, ECC counters via `EccErrCntSel` / `EccErrCnt`, and performance monitoring via `PerfMonCtlClk`, `PerfMonCtrClk_Lo/Hi`, and `PerfMonCtl1` through `PerfMonCtl8` with matching counter low/high registers.

Key bitfield patterns are consistent across channels. `BaseAddrCS0` uses bit 0 for `CSEnable` and bits 1-31 for `BaseAddr`. `AddrSelCS01` maps multiple bank-bit selectors plus `RowLo` and `RowHi`. Address hash registers expose `XorEnable`, `ColXor`, and `RowXor`. ECC selection exposes `EccErrCntCsSel`, `EccErrInt`, and `EccErrCntEn`; the count itself is a 16-bit `EccErrCnt`.

Performance monitor control fields include `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, `SubChanMask`, and `Enable`. Counter low registers expose full 32-bit `Data`; counter high registers expose lower 16-bit `Data`, `Overflow`, and for numbered counters also `ThreshCntEn` and `ThreshCnt`. `PerfMonCtlClk` provides global monitor controls: reset mask, clock gate, global reset, global monitor enable, number of counters, and counter clock enable.

There are no functions, types, includes, or executable logic in this chunk. Its dependency surface is the C preprocessor and whatever driver code includes this header to compose or decode MMIO register values. The integration role is hardware/ABI-sensitive: these constants are the contract between AMD DRM UMC driver code and the ASIC register layout.

Risks are mostly correctness and maintenance risks. Any wrong mask or shift silently writes the wrong hardware bits. The repeated channel pattern is easy to mechanically edit incorrectly, and the chunk boundaries show that consumers must rely on the complete header, not this fragment. The `L` suffix on masks such as `0x80000000L` should be handled carefully in call sites, especially with signedness and 32-bit assumptions.

Study notes: read these macros as generated register-schema data, not hand-authored algorithmic code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; use the shift with the mask when packing fields, and use the mask before shifting when extracting fields. The repeated structure across `UMCCHx_y` is useful for comparing channels and spotting anomalies.
