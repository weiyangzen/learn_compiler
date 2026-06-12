# Chunk Research: chunk_7968d19d3e43_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`
Line range: 1-2406

## Scope

This chunk is the opening slice of the generated DPCS 3.1.4 register-offset header. It contains the AMD MIT-style license, opens the `_dpcs_3_1_4_OFFSET_HEADER` include guard, and defines indirect DPCS register offsets for the `dpcssys_cr0_rdpcstxcrind` address block plus the beginning of `dpcssys_cr1_rdpcstxcrind`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, executable statements, `mm*` macros, `reg*` macros, or `*_BASE_IDX` macros. The visible public surface is 2,371 `ixDPCSSYS_*` offset constants, plus the include-guard define. `CR0` contributes 2,062 indirect offsets; `CR1` contributes the first 309 offsets before the chunk ends mid-`CR1_LANE1` register family.

## APIs And Data Defined

- The exported macro API is a flat list of constants named `ixDPCSSYS_<CR_INSTANCE>_<BLOCK>_<REGISTER>` with 16-bit-looking hexadecimal offsets into an indirect DPCS register space.
- The first address block is documented as `dpcssys_cr0_rdpcstxcrind` with base address `0x0`. It starts at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO 0x0000` and runs through `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN_2 0xe0c8`.
- The second visible address block is `dpcssys_cr1_rdpcstxcrind`, also with base address `0x0`. It starts at `ixDPCSSYS_CR1_SUP_DIG_IDCODE_LO 0x0000` and is still in `CR1_LANE1` when the chunk stops at `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_SMPL_CNT1 0x1186`.
- `CR0` defines supervisor/common PHY controls: `SUP_DIG` and `SUP_ANA` for ID codes, reference clock overrides, MPLLA/MPLLB dividers, HDMI clock overrides, spread-spectrum settings, power-control status/timers, RTUNE, bandgap, analog status, and override outputs.
- `CR0` defines physical lane groups. `LANE0` and `LANE3` are smaller TX-oriented lane slices, while `LANE1`, `LANE2`, and generic `LANEX` include the fuller RX path: RX power states, VCO calibration, CDR/DPLL controls, adaptation controls/status, RX slicer/DFE offsets, MPHY low-speed controls, analog RX/TX controls, and test/measurement registers.
- `CR0_RAWCMN` exposes shared raw-common controls for MPLL override/bandwidth/SSC, lane FSM extension, SRAM initialization, PCS/FW IDs, AON RTUNE values for lanes 0-7, power-gating overrides, VREF stats, resistor override, and common misc configuration.
- `CR0_RAWLANE0` through `CR0_RAWLANE3` and generic `CR0_RAWLANEX` repeat a PCS/PMA lane register pattern with offsets spaced by `0x100` for concrete lanes and `0xe000` for the generic lane template. These include PCS TX/RX override and PCS input/output registers, RX adaptation ACK/FOM and TX pre/main/post direction registers, FSM calibration/status registers, IRQ/status/clear/mask registers, PMA bridge registers, TX/RX control registers, ATE overrides, and OCLA hooks.
- `CR0_RAWAONLANE0` through `CR0_RAWAONLANE3` and generic `CR0_RAWAONLANEX` repeat an always-on lane pattern for AFE/CTLE/DFE offsets, RX phase adjustment, MPLL coarse tune/disable, adaptation done/status, slicer controls, calibration codes, signal detect controls, DCC calibration, firmware config, lane mode override/input, and TX DCC config.
- `CR0_SUPX`, `CR0_LANEX`, `CR0_RAWLANEX`, and `CR0_RAWAONLANEX` appear to be generic/template address ranges for supervisor and lane programming. They mirror concrete supervisor/lane families at high offsets such as `0x8000`, `0x9000`, `0xe000`, and `0x7000`.
- `CR1` repeats the same early structure as `CR0`: supervisor digital/analog controls, then `LANE0`, then the start of the fuller `LANE1` register family.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants used by token-pasting register-list and bitfield macros in AMD display code.

The implied consuming flow is:

1. DCN 3.1.4 display resource code includes `dpcs_3_1_4_offset.h` and the matching `dpcs_3_1_4_sh_mask.h`.
2. Link-encoder/resource macros paste symbolic DPCS register names into offset macro names.
3. Direct `reg*`/`mm*` DPCS macros elsewhere in this same header provide MMIO access-register addresses, while the `ix*` constants in this chunk identify the indirect register address values written through those indexed access paths.
4. Driver code writes an indirect DPCS address, reads or writes the paired indirect DPCS data register, and uses the matching shift/mask constants to update fields.

The chunk therefore affects control flow indirectly. A wrong indirect offset can make later link training, PHY power sequencing, PLL programming, adaptation, calibration, or debug/status polling operate on the wrong DPCS internal register.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe hardware state addresses for DisplayPort/PHY-related DPCS blocks. Consumers can use them to affect reference clock selection, MPLLA/MPLLB programming, HDMI/divider paths, spread-spectrum behavior, bandgap and RTUNE setup, lane power states, TX equalization/termination, RX CDR/DPLL/VCO calibration, adaptation state, MPHY controls, signal detect, DCC calibration, and interrupt status/clear/mask state.
- Repeated lane families encode a strong addressing invariant: concrete raw lanes are mostly offset by `0x100`, while generic template ranges use high offsets. Code that computes or compares lane offsets must preserve these generated relationships.
- `CR0` and `CR1` share offset values within their own indirect spaces. For example both start their supervisor block at `0x0000`; the CR instance selector, not the numeric offset alone, distinguishes the target hardware block.
- The include guard opens in this chunk but closes far later in the full file, so this range is not a standalone compilable header.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` directly includes this header and the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`.
- `dcn314_resource.c` builds link-encoder and HPO DP link-encoder register tables using DPCS macros, including `DPCS_DCN31_MASK_SH_LIST` and `DCN3_1_RDPCSTX_REG_LIST`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` supplies the DPCS mask/shift list shape used by the resource file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` supplies `DCN3_1_RDPCSTX_REG_LIST(id)`, which references RDPCSTX direct-register names whose `reg*` offsets are defined later in this same header, outside this chunk.
- The matching `dpcs_3_1_4_sh_mask.h` gives field-level shifts and masks for many names mirrored here. This offset chunk alone does not define bit positions or legal field values.
- Neighbor DPCS headers such as `dpcs_3_0_0_offset.h`, `dpcs_3_0_3_offset.h`, and `dpcs_4_2_2_offset.h` show related naming conventions, but this file is the DCN 3.1.4 ASIC contract and should not be mechanically substituted with another version.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Changing any offset value can silently redirect indirect PHY programming to a different internal register.
- Macro names are part of the API. Token-pasting users depend on prefixes such as `ixDPCSSYS_CR0_`, instance numbers, lane numbers, and suffixes such as `_OVRD_IN`, `_ASIC_IN`, `_STAT`, `_IRQ_CLR`, and `_BASE`-like variants staying exact.
- `CR0`, `CR1`, and later `CR2` reuse many numeric offsets. Duplicate offset values across CR instances are expected and must not be treated as collisions without the instance prefix.
- Gaps in offset sequences are expected. Examples include supervisor gaps around `0x0023`, MPLL power-control gaps, lane gaps between TX/RX/ANA subgroups, and calibration/status ranges. A dense-range checker would produce false positives.
- Generic `X` ranges such as `LANEX`, `RAWLANEX`, `RAWAONLANEX`, and `SUPX` are intentional generated templates, not accidental duplicates of concrete lanes.
- The visible chunk ends inside `CR1_LANE1_DIG_RX_STAT`. A chunk-local completeness check would falsely report the `CR1_LANE1` family as truncated unless it accounts for the next chunk.
- The direct MMIO `reg*` offsets for RDPCSTX and DPCSSYS indexed access registers are not visible in this range. Consumers usually need both the direct register access path and the indirect `ix*` offsets.
- Manual edits to generated headers are high risk because the matching shift/mask header and resource-table macros must remain in sync with these names.

## Unresolved Cross-Chunk References

- Lines after 2406 continue `CR1_LANE1` beginning with `ixDPCSSYS_CR1_LANE1_DIG_RX_STAT_STAT_CNT_0 0x1187`, then define the rest of `CR1`, all of `CR2`, direct `reg*` DPCS/DCIO/UNIPHY/RDPCSTX/RDPCSPIPE/PWRSEQ display-decode offsets, and the closing `#endif`.
- The full `dpcssys_cr1_rdpcstxcrind` and `dpcssys_cr2_rdpcstxcrind` blocks are outside this chunk, so CR instance symmetry cannot be verified from this slice alone.
- Direct access macros such as `regRDPCSTX0_RDPCSTX_PHY_CNTL6` are outside this chunk but are used by resource code that also depends on DPCS field masks.
- Field-level behavior is unresolved here and must be read from `dpcs_3_1_4_sh_mask.h`.
- The generated source database or script that produced these offsets is not visible, so the reasons for specific gaps, generic-template ranges, and lane-specific omissions remain external to this chunk.
