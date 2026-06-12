# Chunk Research: chunk_1579d88c4703_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`
Line range: 2469-4931

## Scope

This chunk is part of a generated AMDGPU UMC 6.7.0 register shift/mask header. It contains no executable functions, types, storage, includes, or conditional logic. Its API surface is a set of preprocessor constants naming bit positions (`__SHIFT`) and bit masks (`_MASK`) for UMC channel decode, ECC counter, and performance-monitor registers.

The range starts in the middle of `UMCCH6_0_PerfMonCtl7`: only the `Enable` shift and all masks for that control register are visible, while the earlier field shifts are in the previous chunk. The range ends in the middle of `UMCCH6_1_PerfMonCtrClk_Hi`: only the `Data` shift is visible, while the `Overflow` shift and masks continue in the next chunk.

## API Inventory

The visible API consists of 2,154 `#define` constants: 1,074 shift constants and 1,080 mask constants. They are mechanically named as:

- `UMCCH<channel>_<umc>_<Register>__<Field>__SHIFT`
- `UMCCH<channel>_<umc>_<Register>__<Field>_MASK`

The chunk covers these address-block regions:

- Tail of `umc_w_phy_umc0_umcch6_umcchdec`: partial `UMCCH6_0` performance-monitor counter 7 and counter 8 definitions.
- Complete `umc_w_phy_umc0_umcch7_umcchdec`: `UMCCH7_0` base address, address mask/select/hash, ECC counter, clock performance counter, and performance counters 1 through 8.
- Complete `umc_w_phy_umc1_umcch0_umcchdec` through `umc_w_phy_umc1_umcch5_umcchdec`: `UMCCH0_1` through `UMCCH5_1` each define the same register families as `UMCCH7_0`.
- Beginning of `umc_w_phy_umc1_umcch6_umcchdec`: `UMCCH6_1` base address, address mask/select/hash, ECC counter, performance-monitor clock control, `PerfMonCtrClk_Lo`, and the first `PerfMonCtrClk_Hi` field.

Each complete channel block in this range has 290 macros. The partial boundary blocks have 45 visible `UMCCH6_0` macros and 79 visible `UMCCH6_1` macros.

## Register Families And Fields

Address decode registers:

- `BaseAddrCS0` exposes `CSEnable` at bit 0 and `BaseAddr` over bits 31:1.
- `AddrMaskCS01` exposes `AddrMask` over bits 31:1.
- `AddrSelCS01` maps bank and row address selection fields: `BankBit0` through `BankBit3` use 4-bit nibbles, `BankBit4` uses bits 20:16, and `RowLo`/`RowHi` use the top byte nibbles.
- `AddrHashBank0` through `AddrHashBank5` repeat `XorEnable`, `ColXor`, and `RowXor` fields for bank hash configuration.

ECC counter registers:

- `EccErrCntSel` selects chip-select/error counting source with `EccErrCntCsSel`, `EccErrInt`, and `EccErrCntEn`.
- `EccErrCnt` exposes a 16-bit `EccErrCnt` value.

Performance-monitor control and counter registers:

- `PerfMonCtlClk` controls the global performance monitor clock/reset path with `GlblResetMsk`, `ClkGate`, `GlblReset`, `GlblMonEn`, `NumCounters`, and `CtrClkEn`.
- `PerfMonCtrClk_Lo` and `PerfMonCtrClk_Hi` expose the clock counter data path. The high register includes `Data` and, outside the final visible line for `UMCCH6_1`, `Overflow`.
- `PerfMonCtl1` through `PerfMonCtl8` select monitored events and filters with `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, `SubChanMask`, and `Enable`.
- `PerfMonCtrN_Lo` exposes a 32-bit low data word.
- `PerfMonCtrN_Hi` exposes high `Data`, `Overflow`, threshold-count enable, and threshold-count fields.

## Control Flow

There is no C runtime control flow in this chunk. Consumers use the macros when composing register reads, writes, or read-modify-write operations against UMC hardware registers elsewhere in the driver.

The implicit flow is hardware-oriented:

- Address decode fields configure or describe chip-select base/mask selection and bank/row/hash mapping.
- ECC selector fields choose which chip-select/error class feeds the counter, then the counter register reports accumulated ECC events.
- Performance-monitor control fields enable counters, choose event/filter criteria, reset or gate the monitor clock, and expose counter data plus overflow/threshold state.

This header does not define accessors, sequencing rules, locking, or reset ordering. Those behaviors are owned by AMDGPU UMC code that includes this register ABI.

## State And Data Model

The chunk defines no mutable software state. It models hardware register state as fixed 32-bit bitfield positions. State-bearing fields include address base/mask bits, bank/row select bits, per-bank hash XOR masks, ECC count source/enable bits, performance monitor enable/filter bits, raw counter data, overflow flags, and threshold counter fields.

The masks are all integer constants with an `L` suffix and are intended to be combined with shift constants by caller-side helpers. The macros do not encode values themselves and do not validate that supplied values fit, are legal for the ASIC, or preserve reserved bits.

## Dependencies

This chunk depends on surrounding generated AMDGPU register headers for the matching register offset/address constants. The `_sh_mask.h` file supplies bit positions only; actual MMIO register addresses are typically in companion `*_d.h` headers or earlier/later sections of the same generated include set.

The complete semantic API also depends on adjacent chunks of this same source file:

- Earlier lines define the start of `UMCCH6_0_PerfMonCtl7` and prior `UMCCH6_0` register families.
- Later lines complete `UMCCH6_1_PerfMonCtrClk_Hi` and continue through the remaining `UMCCH6_1` and later channel blocks.

External consumers are AMDGPU UMC and RAS/performance-monitoring code that perform register accesses using these constants. No such consumers are visible in this chunk.

## Risks

- Boundary incompleteness is significant: this chunk alone cannot document complete `UMCCH6_0_PerfMonCtl7` or `UMCCH6_1_PerfMonCtrClk_Hi` definitions.
- The file is highly repetitive and likely generated. A single generator, copy/paste, or naming error could affect many channels while appearing visually correct.
- Shift/mask pairs are not type-safe. Callers can apply a mask with the wrong channel or register name and still compile if the macro exists.
- Masks silently define truncation boundaries. If helper code shifts or masks in the wrong order, reserved bits may be cleared or unintended field bits may be set.
- Hardware semantics such as counter reset behavior, overflow clearing, threshold enable encoding, and ECC interrupt selection are not represented by these constants.
- The `L` suffix type width is compiler-target dependent, though Linux builds normally provide an environment where these 32-bit register masks are usable as intended.

## Unresolved Cross-Chunk References

- `UMCCH6_0_PerfMonCtl7` starts before line 2469, so its `EventSelect`, `RdWrMask`, `PriorityMask`, `ReqSizeMask`, `BankSel`, `VCSel`, and `SubChanMask` shifts must be taken from the previous chunk.
- The full `UMCCH6_0` channel block, including address decode, ECC, clock counter, and earlier performance counters, is outside this range.
- `UMCCH6_1_PerfMonCtrClk_Hi` continues after line 4931 with `Overflow` and masks, and the `UMCCH6_1_PerfMonCtl1` through later counter definitions are in the next chunk.
- Register offset definitions and any field-value enumerations are not present here; consumers must resolve them from companion generated headers and AMDGPU UMC implementation files.
- Runtime access ordering, locking, and hardware errata handling are not visible in this generated mask header.
