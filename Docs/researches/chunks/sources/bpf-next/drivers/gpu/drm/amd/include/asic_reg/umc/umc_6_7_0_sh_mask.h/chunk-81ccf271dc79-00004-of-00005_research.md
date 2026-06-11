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
