# Chunk Research: chunk_265ff80d022a_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`  
Line range: 7779-10415

## Scope

This chunk is a generated AMD DCN 2.0 register-offset header slice. It contains preprocessor constants only: `#define mm... <offset>` register-address macros and their paired `#define mm..._BASE_IDX <base-index>` macros. There are no C functions, structs, enums, variables, branches, loops, or executable statements in the requested range.

Within the requested lines there are 2401 `#define` lines: 1200 register-offset macros and 1201 `_BASE_IDX` macros. The count is intentionally uneven because line 7779 is the `_BASE_IDX` for `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`, whose offset macro is immediately before this chunk. Every `_BASE_IDX` value visible in this chunk is `2`. The visible register offsets run from `0x1551` through `0x1f17`.

The slice begins in the middle of the `MPCC_OGAM6` output-gamma register set, covers complete `MPCC_OGAM7`, MPC OCSC/perfmon, OPP, ODM, OTG0-OTG5, OPTC misc/perfmon, DIO I2C/misc blocks, and ends in the middle of the `HPD0` block.

## APIs And Data Surface

The public API surface is macro-only and becomes available to any C file including `dcn/dcn_2_0_0_offset.h`, usually through DCN register lists and AMDGPU/DC register-access helpers. These macros name memory-mapped display-engine registers; callers combine the offset macro and `_BASE_IDX` macro with generated field mask/shift headers such as `dcn_2_0_0_sh_mask.h`.

Major macro families visible in this chunk:

- `mmMPCC_OGAM6_*`: tail of MPCC output-gamma RAM A/B region programming for MPCC instance 6. The chunk starts at `RAMA_REGION_24_25_BASE_IDX`, then covers remaining `RAMA_REGION_26_27` through `RAMA_REGION_32_33`, all RAM B start/slope/end controls for B/G/R channels, and RAM B region pairs `0_1` through `32_33`.
- `mmMPCC_OGAM7_*`: complete output-gamma register block for MPCC instance 7, including mode, LUT index/data/RAM control, RAM A and RAM B start/slope/end controls, and RAM A/B region-pair entries.
- `mmMPC_*`: MPC output CSC and global MPC controls, including OCSC test/debug, C11/C12/C33 coefficient groups, denormal clamp, shared MPC clock-gating/control, memory power controls/status, 3D LUT controls, output muxing, output color-format control, and MPC top-level debug/status/spare registers.
- `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`, and `mmDC_PERFMON19_*`: generated performance-counter control/state/value registers for MPC, OPP, and OPTC performance-monitor address blocks.
- `mmBL1_*` and `mmABM0_*`: ABM/backlight control surface, including PWM controls, current/target pixel luminance, ambient-light controls, histogram bins, backlight output/current values, master enable, pipe selection, debug bus, and BLS control.
- `mmFMT0_*` through `mmFMT5_*`: six OPP formatter blocks. Each instance exposes bit-depth, control, CLAMP/LIMIT/component bit-reduction, dynamic-expansion control, dithering controls, CRC control/signature, and CRC debug registers.
- `mmDPG0_*` through `mmDPG5_*`: six display pattern generator blocks with mode/control, color component, random-seed, test-debug index/data, and audio test registers.
- `mmOPPBUF0_*` through `mmOPPBUF5_*`, `mmOPP_PIPE0_*` through `mmOPP_PIPE5_*`, and `mmOPP_PIPE_CRC0_*` through `mmOPP_PIPE_CRC5_*`: per-pipe buffer, bias, clamp, cursor, and pipe CRC register offsets.
- `mmOPP_*` and `mmDSCRM0_*` through `mmDSCRM5_*`: OPP top-level memory-power controls/status and per-instance DSCRM control.
- `mmODM0_*` through `mmODM5_*`: six output data merger slices with memory power control/status and combine/split control registers.
- `mmOTG0_*` through `mmOTG5_*`: six output timing generator blocks. Each instance includes vertical/horizontal timing, blanking/sync, control/status, vertical update/ready/interrupt controls, stereo, CRC, test-pattern, underflow, blank-data color, static-screen, GSL, keepout, global/manual trigger, DRR, request, DSC start position, pipe-update status, and spare registers.
- `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`, `mmODM_MEM_PWR_*`, and `mmOPTC_MISC_SPARE_REGISTER`: OPTC misc block controls shared across timing/output-data-merger paths.
- `mmDC_I2C_*`: DIO I2C controller and DDC status/speed/setup/transaction/data registers, plus EDID-detect and read-request interrupt registers.
- `mmDIO_*`, `mmDCE_VCE_CONTROL`, and `mmDIG_SOFT_RESET`: DIO scratch, memory-power, clock, power-management, soft-reset, HDMI RX-status timer, PSP interrupt, and generic interrupt message/clear registers.
- `mmHPD0_*`: beginning of hot-plug-detect block 0, through interrupt status/control, HPD control, and fast-train control.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is imposed by consumers:

1. DCN 2.0 driver code includes generated register-offset and mask headers.
2. Per-block register tables or direct register-access macros select an `mm...` offset plus its `_BASE_IDX`.
3. Driver logic reads, writes, or updates hardware registers through MMIO helpers.
4. Field-level interpretation and modification come from companion mask/shift constants outside this chunk.

The repeated instance layout encodes hardware topology rather than software flow. For example, `FMT0` through `FMT5`, `DPG0` through `DPG5`, `ODM0` through `ODM5`, and `OTG0` through `OTG5` expose identical or near-identical register sets at regularly spaced offsets, letting higher-level display code apply the same formatter, pattern-generator, merger, or timing logic to different pipes.

## State

The chunk itself introduces immutable compile-time constants. It does not allocate memory or own runtime state.

The macros describe hardware state that may be read or written by the DCN display driver:

- Color pipeline state: MPCC output-gamma LUTs and regions, MPC output CSC coefficients, OPP formatter/clamp/dither/CRC controls.
- Display timing state: OTG timing, blanking, sync, vertical update, interrupt, CRC, stereo, DRR, DSC start-position, and pipe-update status registers.
- Pipe and merger topology state: OPP pipe controls, OPP buffers, ODM combine/split controls, source-select registers, and output mux/color-format controls.
- Power and clock state: MPC, OPP, ODM, OPTC, and DIO memory-power/status controls plus DIO/OPTC clock controls.
- Diagnostics and counters: DC performance monitors, CRC signatures/debug, pattern generators, debug-bus controls, scratch registers, and spare registers.
- External connector/service state: I2C/DDC transaction/status registers, EDID detect, HPD0 interrupt/control registers, DIO PSP/generic interrupt registers.

Correctness depends on exact macro names, numeric offsets, and `_BASE_IDX` values matching the DCN 2.0 hardware register specification.

## Dependencies

Visible dependencies:

- Header context and guard from earlier in the file: `_dcn_2_0_0_OFFSET_HEADER`.
- Address-block comments in this chunk identify the generated register namespaces and base-address groupings, including `dce_dc_mpc_*`, `dce_dc_opp_*`, `dce_dc_optc_*`, and `dce_dc_dio_*`.
- Companion generated headers in the same ASIC register family are needed for field-level access, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`.
- AMDGPU/DC register-access conventions consume `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` pairs. The names are designed for generated register-list macros and MMIO helpers rather than standalone use.
- Hardware block dependencies are implicit: MPCC/MPC/OPP/ODM/OTG/OPTC/DIO/HPD registers are meaningful only in the DCN 2.0 display pipeline and require the surrounding driver sequencing for clocks, memory power, pipe topology, timing validation, and interrupt handling.

## Risks

- Boundary incompleteness: this chunk starts with a `_BASE_IDX` whose offset macro is outside the requested range, and it ends before the final HPD0 register in the local block. A merged per-file report must not treat this chunk as a complete MPCC_OGAM6 or HPD0 inventory.
- Generated-header typo risk is high. A single wrong digit in an offset can send MMIO access to the wrong register, affecting display timing, clock/power state, color conversion, interrupts, DDC/I2C transactions, or hot-plug handling.
- Macro naming is part of the API. Register-list code may use token-pasting or fixed suffix conventions, so changing prefixes, instance numbers, underscores, or `_BASE_IDX` names can break builds even if numeric offsets are unchanged.
- Instance regularity can hide copy/paste errors. The `FMT`, `DPG`, `OPPBUF`, `OPP_PIPE`, `ODM`, and `OTG` blocks repeat across instances with regular offset strides; a mistaken instance number or offset may compile but target a different pipe.
- Field-header alignment is critical. These offsets must be paired with matching masks/shifts from the DCN 2.0 mask header; mixing DCN versions or related ASIC headers would produce invalid hardware programming.
- Several controls are stability-sensitive: OTG timing/interrupt/DRR/DSC controls, DIO clock/power/reset and I2C/DDC transaction registers, HPD interrupt controls, and memory-power controls can cause blank displays, missed hotplug events, failed EDID reads, or unstable display output if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before 7779 contain the beginning and most of the `MPCC_OGAM6` block, including `RAMA_REGION_24_25`; this chunk only contains that register's `_BASE_IDX` and the tail of the instance.
- Lines before 7779 also define earlier MPCC/MPC register blocks needed to compare instance patterns and verify whether `MPCC_OGAM7` mirrors all prior MPCC output-gamma instances.
- Lines after 10415 continue `dce_dc_dio_hpd0_dispdec` with `mmHPD0_DC_HPD_TOGGLE_FILT_CNTL` and its `_BASE_IDX`, then proceed into HPD1 and later HPD blocks. This chunk only covers the first four HPD0 registers.
- Field-level meanings for every offset in this chunk are outside this file slice and must be joined with `dcn_2_0_0_sh_mask.h` or the upstream register database.
- Runtime sequencing, register-table construction, and actual MMIO access are outside this generated header, in AMDGPU/DC source files that include the generated DCN register headers.
