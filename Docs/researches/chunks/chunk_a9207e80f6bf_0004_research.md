# Chunk Research: chunk_a9207e80f6bf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_sh_mask.h`  
Line range: 7390-9850

## Scope

This chunk is a generated AMDGPU UMC 6.7.0 register shift/mask header segment. It contains only C preprocessor macro definitions and register-block comments; there are no functions, structs, enums, executable statements, or direct include directives in this slice.

The visible macro API exposes bit shifts and bit masks for UMC channel decode registers, ECC error count registers, and performance monitor registers. The range starts in the middle of `UMCCH5_2` performance counter high-register fields, covers full channel decode/perf-monitor macro sets for `UMCCH6_2`, `UMCCH7_2`, `UMCCH0_3`, `UMCCH1_3`, `UMCCH2_3`, `UMCCH3_3`, and `UMCCH4_3`, then ends inside the early address-hash definitions for `UMCCH5_3`.

## APIs and Macro Families

The public surface is the macro namespace itself. Consumers include this header to construct, mask, or decode 32-bit MMIO register values for UMC instances/channels. Macro names follow:

`UMCCH<channel>_<umc_instance>_<RegisterName>__<FieldName>__SHIFT`  
`UMCCH<channel>_<umc_instance>_<RegisterName>__<FieldName>_MASK`

Visible address blocks:

- `umc_w_phy_umc2_umcch6_umcchdec`: full `UMCCH6_2` block begins at line 7486.
- `umc_w_phy_umc2_umcch7_umcchdec`: full `UMCCH7_2` block begins at line 7817.
- `umc_w_phy_umc3_umcch0_umcchdec`: full `UMCCH0_3` block begins at line 8148.
- `umc_w_phy_umc3_umcch1_umcchdec`: full `UMCCH1_3` block begins at line 8479.
- `umc_w_phy_umc3_umcch2_umcchdec`: full `UMCCH2_3` block begins at line 8810.
- `umc_w_phy_umc3_umcch3_umcchdec`: full `UMCCH3_3` block begins at line 9141.
- `umc_w_phy_umc3_umcch4_umcchdec`: full `UMCCH4_3` block begins at line 9472.
- `umc_w_phy_umc3_umcch5_umcchdec`: partial `UMCCH5_3` block begins at line 9803 and continues beyond this chunk.

Repeated register families in the full blocks:

- `BaseAddrCS0`: `CSEnable` at bit 0 and `BaseAddr` covering bits 1-31.
- `AddrMaskCS01`: `AddrMask` covering bits 1-31.
- `AddrSelCS01`: bank-bit selectors and row selectors, with `BankBit0..3` using 4-bit fields, `BankBit4` using a 5-bit field, and `RowLo`/`RowHi` occupying the top byte nibbles.
- `AddrHashBank0..5`: each bank hash register has `XorEnable`, `ColXor`, and `RowXor` fields.
- `EccErrCntSel` and `EccErrCnt`: select/count ECC errors by chip-select and interrupt/count enable bits.
- `PerfMonCtlClk`, `PerfMonCtrClk_Lo`, and `PerfMonCtrClk_Hi`: global performance monitor clock/control and clock counter fields.
- `PerfMonCtl1..8`, `PerfMonCtr1..8_Lo`, and `PerfMonCtr1..8_Hi`: eight per-channel programmable performance counters, each with event selection/filtering, low 32-bit data, and high data/overflow/threshold fields.

The chunk also includes the tail of `UMCCH5_2_PerfMonCtr5_Hi` and the `UMCCH5_2` performance monitor control/counter sets for counters 6-8 at lines 7390-7483. Those depend on the preceding chunk for the earlier `UMCCH5_2` address decode and counters 1-5 definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is source ordering:

1. Finish a partial `UMCCH5_2` performance monitor section.
2. Emit complete, repeated macro groups for channel 6 and channel 7 of UMC instance 2.
3. Emit complete, repeated macro groups for channels 0-4 of UMC instance 3.
4. Start channel 5 of UMC instance 3 and stop after `UMCCH5_3_AddrHashBank3__ColXor__SHIFT`.

At compile time, downstream driver code may combine these macros with register offsets from companion headers to perform read/modify/write operations. This chunk itself has no branches, loops, side effects, or initialization sequence.

## State and Data Model

The represented state is hardware register bit layout:

- Address decode state: chip-select enable/base address, address masks, bank/row selector mapping, and bank hash XOR configuration.
- ECC state: selected chip-select for ECC error counting, ECC interrupt selector bits, counter enable, and a 16-bit ECC error count field.
- Performance monitor state: global reset mask and enable bits, counter clock enable, clock-counter data/overflow, event selection, read/write/priority/request-size filters, bank/VC/subchannel filters, per-counter enable bits, data fields, overflow bits, and threshold-count fields.

All masks are 32-bit constants with an `L` suffix. Shifts are small hexadecimal integer constants. The macros do not store mutable software state; they encode the hardware ABI expected by AMDGPU UMC code.

## Dependencies and Integration

This file depends on the wider generated ASIC register header set:

- Companion address headers provide register offsets for names matching these shift/mask macros.
- Driver code elsewhere is expected to use local register helper macros or MMIO helpers to apply `*_MASK` and `*_SHIFT` values.
- The macro names must remain synchronized with generated register definitions for UMC 6.7.0. The repetition across channels suggests automated generation from a hardware register database.

No local `#include` or C symbol dependency appears in this slice. Dependencies are therefore semantic: naming consistency, bit-position correctness, and matching channel/UMC-instance topology.

## Risks

- Off-by-one or copied mask/shift mistakes would silently corrupt MMIO bitfield access. Because the file is macro-only, normal type checking cannot catch a mask assigned to the wrong field or channel.
- The chunk is highly repetitive. Manual edits are risky because a single inconsistent `UMCCHx_y` prefix, field width, or mask can affect only one channel while nearby channels appear correct.
- Consumers must not infer register offsets from these macros. These macros describe fields only; using them without the matching offset definitions would be incomplete.
- The `L` suffix assumes the usual kernel C integer environment. Most constants are 32-bit masks, but sign and promotion behavior can still matter if external code stores them in signed types.
- Partial chunk boundaries can hide paired definitions. This range starts after some `UMCCH5_2` definitions and ends before the rest of `UMCCH5_3`; validating completeness requires adjacent chunks.

## Unresolved Cross-Chunk References

- `UMCCH5_2` is incomplete at the start. Lines before 7390 should contain the address decode, ECC, clock control, and earlier performance monitor definitions for this channel, plus the start of `UMCCH5_2_PerfMonCtr5_Hi`.
- `UMCCH5_3` is incomplete at the end. Lines after 9850 should contain the rest of `AddrHashBank3`, `AddrHashBank4..5`, ECC fields, and performance monitor fields for this channel.
- Whole-file context is needed to confirm the complete UMC topology, neighboring `umc2` channels before `UMCCH5_2`, and channels after `UMCCH5_3`.
- Downstream use sites are outside this header. This chunk does not show which UMC routines consume the perf monitor, ECC, or address decode macros, so behavioral impact must be inferred from macro names and register layout only.
