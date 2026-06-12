# Chunk Research: chunk_4305f774c370_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`
Line range: 2472-4858

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 register-offset header. It contains C preprocessor `#define` constants for indexed DPCS PHY/register offsets, not executable code. The range starts inside the `CR0_RAWAONLANE0` all-on lane register block at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_MAP 0x400a`, continues through the end of several CR0 blocks, transitions into CR1 supervisor/lane/raw blocks, and ends one macro into the `CR1_RAWAONLANE3` block at `ixDPCSSYS_CR1_RAWAONLANE3_DIG_AFE_ATT_IDAC_OFST 0x4300`.

The visible content is part of the public macro surface exposed by this header to DCN 3.1.5 display resource code. It has no structs, functions, enums, inline helpers, branches, loops, or runtime statements. The chunk includes 2,383 `#define` lines, all with hexadecimal numeric values.

## APIs And Data Defined

The API surface is a set of `ixDPCSSYS_*` constants. These names encode DPCS instance, register sub-block, lane or pseudo-lane, digital/analog register group, and register name. Consumers use them as compile-time offsets for indexed DPCS register access through the DPCS CR address/data aperture defined elsewhere in this same header.

Major visible groups are:

- `CR0_RAWAONLANE0` through `CR0_RAWAONLANE3` and `CR0_RAWAONLANEX`: all-on lane digital registers for RX adaptation, DFE offsets, slicer control, MPLL status/control, signal-detect calibration, DCC calibration, firmware MM/adaptation/calibration config, lane transceiver mode, and TX DCC config. The lane-specific blocks use offsets `0x4000`-style through `0x4351`; the generic `LANEX` block uses `0x7000`-`0x7051`. This chunk starts after the first ten `RAWAONLANE0` entries, so that block is incomplete in this chunk.
- `CR0_SUPX_DIG` and `CR0_SUPX_ANA`: supervisor/common pseudo-instance registers covering ID code, MPLL override/status, common state, SRAM/init signals, OCLA, power/override signals, AON common RTUNE values, background/VREF/reserved analog controls, RTUNE config/status, and analog override outputs. The visible offsets run in the `0x8000`, `0x8040`, and `0x8080` ranges.
- `CR0_LANEX_DIG` and `CR0_LANEX_ANA`: generic CR0 lane registers for ASIC/override inputs and outputs, TX/RX power control, TX DCC DAC controls, RX VCO calibration, RX alignment/LBERT/CDR/DPLL/adaptation controls, RX status counters, analog TX/RX override outputs, and analog TX/RX measurement/reserved controls. These occupy `0x9000`-`0x90ff`.
- `CR0_RAWMEM_DIG`: two raw memory aliases, `ROM_CMN0_B0_R0 0xa000` and `RAM_CMN0_B0_R0 0xc000`.
- `CR0_RAWLANEX_DIG`: generic raw lane PCS/PMA/ATE/TX/RX control registers from `0xe000` through `0xe0c8`, including PCS transform overrides, PMA transform overrides, TX/RX FSM/control/status, OCLA hooks, and ATE override registers.
- `CR1_SUP_DIG` and `CR1_SUP_ANA`: CR1 supervisor/common registers with the same shape as CR0 supervisor but based at `0x0000`, `0x0040`, and `0x0080`.
- `CR1_LANE0` through `CR1_LANE3`: CR1 lane digital and analog register blocks. Lanes 1 and 2 contain full 171-line digital blocks plus 32-line analog blocks. Lanes 0 and 3 contain shorter visible digital/analog subsets in this chunk, centered on ASIC/TX controls, RX status counters, and TX analog registers.
- `CR1_RAWCMN_DIG`: raw common CR1 registers at `0x2000`-`0x2040`, including common control, MPLLA/MPLLB override controls, lane FSM extension, SRAM init, OCLA, PCS/FW ID codes, AON common RTUNE arrays, power-gating/resistance/reference overrides, and misc config.
- `CR1_RAWLANE0` through `CR1_RAWLANE3`: raw per-lane PCS/PMA/TX/RX control registers using the same `0x3000`-style shape per lane, with stride offsets through `0x33c8`.
- `CR1_RAWAONLANE0` through `CR1_RAWAONLANE2`: full all-on raw lane digital blocks for CR1 at `0x4000`-`0x4251`.
- `CR1_RAWAONLANE3`: only the first visible define, `AFE_ATT_IDAC_OFST 0x4300`, appears before the requested range ends.

The chunk deliberately repeats many register names across CR0/CR1 and lane instances with different prefixes and strided numeric offsets. Within a given lane family, offsets generally advance by `0x100` per lane: for example CR1 raw lane blocks begin at `0x3000`, `0x3100`, `0x3200`, and `0x3300`, while CR1 raw all-on lane blocks begin at `0x4000`, `0x4100`, `0x4200`, and then continue into `0x4300` in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor.

The implied consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes `dpcs/dpcs_4_2_2_offset.h` with the matching `dpcs/dpcs_4_2_2_sh_mask.h`.
2. Resource and register-table macros paste or reference DPCS register names to obtain `ixDPCSSYS_*` indexed offsets.
3. Display code uses the DPCS CR address/data registers and DPCS base segment data to read or write the selected PHY/register index.
4. Hardware state changes happen in those consumers, not in this header.

Bad values in this chunk would affect control flow indirectly by causing later read/write helpers to target the wrong DPCS indexed register. Since many blocks are stride-generated and similarly named, copy or generator mistakes could compile cleanly while programming the wrong lane, common block, MPLL, RX adaptation, TX DCC, OCLA, or ATE control.

## State And Data Effects

This chunk has no mutable software state. It defines compile-time numeric constants that represent hardware register offsets.

The hardware state represented by these offsets includes:

- RX adaptation and equalization state: ATT/VGA/CTLE, DFE taps, slicer controls, adaptation done/status, FOM, IQ phase adjust, and calibration codes.
- PLL and common analog state: MPLLA/MPLLB override, bandwidth, SSC, PMIX, BG, RTUNE, VREF, RCAL, SRAM init, and common power/resistance/reference override signals.
- Lane TX/RX state: power-state timing, TX DCC DAC controls, RX VCO/CDR/DPLL controls, link BERT hooks, RX status counters, and ASIC override in/out paths.
- Diagnostic/test state: OCLA, ATE override registers, PCS/PMA transform override registers, firmware ID/config registers, raw memory aliases, and statistics/status registers.

The constants are part of the ABI between generated register headers and the AMD display driver source. Their observable effect occurs only when consumers use them to calculate indexed MMIO accesses.

## Dependencies

- The header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, which is the visible DCN 3.1.5 resource consumer for this ASIC register map.
- The paired field definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`; this offset chunk alone does not define bit masks or shifts.
- Earlier lines in the same file define the DPCS CR address/data aperture macros such as `regDPCSSYS_CR*_DPCSSYS_CR_ADDR`, `regDPCSSYS_CR*_DPCSSYS_CR_DATA`, and their `*_BASE_IDX` segment selectors. Those are needed to understand how `ixDPCSSYS_*` offsets become actual hardware operations.
- Closely related generated headers such as `dpcs_4_2_0_offset.h`, `dpcs_4_2_3_offset.h`, and `dpcs_3_1_4_offset.h` expose similar symbols and values. They are useful for comparison, but this file remains the DPCS 4.2.2 contract for the including DCN 3.1.5 code.
- Runtime access depends on AMD display register helpers and generated register-table macros outside this chunk. This header only contributes constants.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. A one-digit offset error can redirect an indexed register access to a different PHY register without creating a compiler error.
- Prefixes are semantically important. `CR0` versus `CR1`, `LANE2` versus `RAWLANE2`, and `RAWAONLANE2` versus `RAWAONLANE3` are distinct address spaces even when suffix names match.
- Repetition and striding are intentional. The many duplicated suffixes across lanes and instances should not be deduplicated or renamed; token-pasting users may require the exact macro spellings.
- The chunk starts and ends mid-logical-block. `CR0_RAWAONLANE0` is missing its first entries from the previous chunk, and `CR1_RAWAONLANE3` continues after this range. Chunk-local completeness checks must account for those boundaries.
- Some lane blocks in the visible range are shorter than others, especially `CR1_LANE0` and `CR1_LANE3`, because their omitted portions are outside this chunk or not generated in the same shape as full lane blocks. A report or validator should distinguish actual missing macros from range boundaries.
- Offset aliases and gaps can be intentional in generated hardware maps. Sequential numeric checks should allow holes such as control/status subranges and reserved spaces.
- Since these are preprocessor macros, changing a name may break compilation wherever the symbol is referenced, while changing a value may compile but change hardware behavior.

## Unresolved Cross-Chunk References

- Lines before 2472 contain the include guard, DPCS CR aperture definitions, CR0 supervisor/common/lane/raw lane blocks, and the first part of `CR0_RAWAONLANE0`. The missing `RAWAONLANE0` entries before `RX_PHSADJ_MAP` are needed for a complete CR0 all-on lane map.
- Lines after 4858 contain the rest of `CR1_RAWAONLANE3`, later CR instances, file-local special-case RDPCSPIPE defines, and the closing `#endif`.
- The matching `dpcs_4_2_2_sh_mask.h` field masks are outside this chunk, so bit-level semantics for each offset cannot be verified here.
- The generated source database for DPCS 4.2.2 is not visible in this chunk. The reason for any gaps, aliases, pseudo-lane `LANEX`/`SUPX` blocks, and instance-specific omissions must be confirmed against the generator or full-file merged report.
- Actual call sites that read/write these indexed registers are outside this chunk. This report can identify exported offsets and likely hardware domains, but not which registers are programmed during boot, link training, power management, or diagnostics.
