# Chunk Research: chunk_5a2f8ef0c07c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_7_0_offset.h`
Line range: 1-2524

## Scope

This chunk is the opening portion of an AMDGPU ASIC register-offset header for UMC 6.7.0. It contains the license banner, the start of the include guard `_umc_6_7_0_OFFSET_HEADER`, one MCA UMC status/address map, and a large generated table of `#define` constants for UMC channel decoder registers. There is no executable C control flow in this slice; the functional surface is the exported macro namespace consumed by other AMDGPU register access code.

The visible chunk defines 2,372 macros, including the include-guard macro. Every register offset macro is paired with a `_BASE_IDX` macro that selects the register base index used by the AMDGPU register access helpers.

## APIs And Exported Macros

The public API is entirely preprocessor macros:

- Include guard: `_umc_6_7_0_OFFSET_HEADER`.
- MCA block macros for `umc_w_phy_umc0_mca_ip_umc0_mca_map`, base address comment `0x50f00`: `regMCA_UMC_UMC0_MCUMC_STATUST0`, `ADDRT0`, `MISC0T0`, `IPIDT0`, and `SYNDT0`, each with `_BASE_IDX 0`.
- UMC channel decoder macros under names of the form `regUMCCH<channel>_<umc_instance>_<register>` and `regUMCCH<channel>_<umc_instance>_<register>_BASE_IDX`.
- Register groups visible per channel include address decode registers (`BaseAddrCS0`, `AddrMaskCS01`, `AddrSelCS01`), address hashing registers (`AddrHashBank0` through `AddrHashBank5`), ECC counter registers (`EccErrCntSel`, `EccErrCnt`), and performance monitor registers (`PerfMonCtlClk`, `PerfMonCtrClk_Lo`, `PerfMonCtrClk_Hi`, `PerfMonCtl1` through `PerfMonCtl8`, and corresponding low/high counter halves).
- For `umc0` channels 0-3 only, this chunk also exposes `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap`. Those fields are not present in the later visible blocks for `umc0` channels 4-7 or `umc1` through `umc3`.

## Address Block Coverage

Visible address blocks:

- Lines 28-41: `umc_w_phy_umc0_mca_ip_umc0_mca_map`, base `0x50f00`, 10 register/base-index macros.
- Lines 42-385: `umc0` channels 0-3, bases `0x50000`, `0x51000`, `0x52000`, and `0x53000`, 82 macros per channel.
- Lines 386-705: `umc0` channels 4-7, bases `0x150000` through `0x153000`, 76 macros per channel.
- Lines 706-1345: `umc1` channels 0-7, bases `0x250000` through `0x253000` and `0x350000` through `0x353000`, 76 macros per channel.
- Lines 1346-1985: `umc2` channels 0-7, bases `0x450000` through `0x453000` and `0x550000` through `0x553000`, 76 macros per channel.
- Lines 1986-2465: `umc3` channels 0-5, bases `0x650000`, `0x651000`, `0x652000`, `0x653000`, `0x750000`, and `0x751000`, 76 macros per channel.
- Lines 2466-2524: start of `umc3` channel 6, base `0x752000`, visible through `regUMCCH6_3_PerfMonCtr5_Hi` at offset `0x180b52`. This block is incomplete in this chunk.

The first four `umc0` channel decoder blocks use `_BASE_IDX 0` and offsets in the low range beginning at `0x0000`, `0x0400`, `0x0800`, and `0x0c00`. Starting at `umc0` channel 4 and continuing through the visible later blocks, `_BASE_IDX` is `1`, and offsets are presented in larger windows such as `0x40000`, `0x80000`, `0xc0000`, `0x100000`, `0x140000`, and `0x180000` plus channel-relative increments.

## Control Flow

There is no runtime control flow, no functions, and no conditional feature logic beyond the header guard. Inclusion control is:

1. The compiler/preprocessor checks `_umc_6_7_0_OFFSET_HEADER`.
2. If not already defined, the macro table becomes visible.
3. Downstream register access code can use the `reg...` offset macro with its matching `reg..._BASE_IDX` macro.

Because this is a constant table, behavior is determined by consumers that combine these offsets and base indexes with MMIO/register access helpers elsewhere in the AMDGPU driver.

## State And Data Model

The represented state is hardware register addressing metadata, not software-owned mutable state. The naming scheme encodes:

- UMC instance in the suffix after the underscore, for example `regUMCCH2_3_*` means channel 2 of UMC instance 3.
- Channel index in `UMCCH<channel>`.
- Register semantic name after the instance suffix.
- Register offset as the macro value.
- Register base segment as `_BASE_IDX`, either `0` or `1` in this visible chunk.

The repeated register layout implies a generated or specification-derived mapping where channel-relative offsets repeat across instances while higher address bits and base index distinguish physical register aperture placement.

## Dependencies

This chunk has no `#include` directives and declares no types. Its dependencies are implicit:

- It depends on the AMDGPU register access convention that pairs `regFOO` with `regFOO_BASE_IDX`.
- It is likely consumed by UMC driver code and by generated mask/shift headers for the same IP version, especially companion files named like `umc_6_7_0_sh_mask.h`.
- Correctness depends on ASIC register specifications for UMC 6.7.0 and on the base address/index tables used by AMDGPU's low-level register read/write macros.

## Risks

- Offset or `_BASE_IDX` mismatches are high impact because consumers will read or write the wrong hardware register. This is especially risky where the same channel-relative offset appears under multiple base indexes.
- The table is highly repetitive, so manual edits are error-prone. The missing `UMC_CONFIG`, `EccCtrl`, and `UmcLocalCap` macros in later blocks may be intentional hardware layout differences, but any generator/template drift would be hard to catch by inspection.
- The chunk boundary cuts through the `umc3` channel 6 block. Any analysis of per-channel completeness must include the next chunk.
- There is no local compile-time validation that each offset macro has a matching `_BASE_IDX`, that all channels have expected registers, or that address-block comments agree with macro values.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but not closed within line 1-2524; the terminating `#endif` must appear in a later chunk.
- `umc3` channel 6 is incomplete at the chunk boundary. The matching `_BASE_IDX` for `regUMCCH6_3_PerfMonCtr5_Hi` and the remaining performance counter macros are expected in the next chunk.
- Blocks for `umc3` channel 7 and any additional MCA, control, or later UMC blocks are outside this chunk.
- Consumers that define how `_BASE_IDX` maps to real MMIO base addresses are outside this header slice.
