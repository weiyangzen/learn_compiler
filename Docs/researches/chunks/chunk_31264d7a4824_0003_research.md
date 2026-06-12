# Chunk Research: chunk_31264d7a4824_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 5238-7886

## Scope

This chunk is a middle slice of the generated DCN 2.1.0 register-offset header for AMD display hardware. It contains preprocessor definitions only: each hardware register symbol has an offset macro and a paired `_BASE_IDX` macro used by display code to calculate the final MMIO address.

The requested range starts inside the `CM3` color-management register block and ends inside the `ODM3` OPTC input block. It covers 2,398 `#define` lines: 1,199 register-offset macros and 1,199 paired base-index macros. The visible register offset range is `0x1184` through `0x1aff`; all visible `_BASE_IDX` values are `2`.

## APIs And Data Defined

- The chunk defines C preprocessor symbols, not functions or types. There is no standalone C API, but the symbols are consumed as register-table inputs by DCN 2.1 display code.
- `mmCM3_*` continues color-management block 3: degamma RAM A/B tail entries, blend gamma RAM A/B, HDR multiplier, memory power controls/status, shaper LUT/RAM, 3D LUT controls/data, and CM debug index/data.
- `mmDC_PERFMON14_*`, `mmDC_PERFMON15_*`, and `mmDC_PERFMON16_*` define display performance-counter register groups for DPP3, MPC, and OPP-related blocks.
- `mmMPCC0_*` through `mmMPCC7_*` define per-compositor-pipe control, alpha, gain, background, status, and memory-power registers.
- `mmMPC_*`, `mmADR_*`, `mmCFG_*`, and `mmCUR_*` define global MPC clock/reset/CRC/perfmon/vupdate-lock/out-mux/denorm registers.
- `mmMPCC_OGAM0_*` through `mmMPCC_OGAM7_*` define output-gamma register sets for eight MPCC instances, including LUT index/data/control, RAM A/B start/slope/end/region registers, memory power, and test debug.
- `mmMPC_OUT*_CSC_*` and `mmMPC_OUT_CSC_COEF_FORMAT` define MPC output color-space-conversion coefficient and mode registers for outputs 0-3.
- `mmBL1_PWM_*` defines ABM/backlight PWM ambient-light and lock registers for ABM instance 0.
- `mmFMT0_*` through `mmFMT5_*`, `mmDPG0_*` through `mmDPG5_*`, `mmOPPBUF0_*` through `mmOPPBUF5_*`, `mmOPP_PIPE0_*` through `mmOPP_PIPE5_*`, and `mmOPP_PIPE_CRC0_*` through `mmOPP_PIPE_CRC5_*` define output-pixel-processor format, display-pattern-generator, buffer, pipe-control, and CRC registers for six OPP instances.
- `mmOPP_TOP_CLK_CONTROL` defines the OPP top-level clock-control register.
- `mmDSCRM0_*` through `mmDSCRM5_*` define DSC forward-config registers for six OPP-side DSCRM instances.
- `mmODM0_*`, `mmODM1_*`, `mmODM2_*`, and the beginning of `mmODM3_*` define OPTC input/ODM data-source, format, bytes-per-pixel, width, clock, memory-config, and spare-register offsets. The `ODM3` block is incomplete in this chunk.

## Control Flow

There is no executable control flow in this range. Runtime use happens indirectly through macro expansion in display driver code:

- DCN 2.1 resource setup includes this header with `dcn_2_1_0_sh_mask.h`.
- Register-list macros such as `SRI`, `SRII`, and `SR` compute register addresses as `BASE(mm..._BASE_IDX) + mm...`.
- `dcn21_resource.c` instantiates arrays such as OPP register tables with `OPP_REG_LIST_DCN20(id)`, which depends on the visible `FMT*`, `DPG*`, `OPPBUF*`, and `OPP_PIPE*` offset macros.
- MPC code uses register-list macros such as `MPC_REG_LIST_DCN2_0`, `MPC_OUT_MUX_REG_LIST_DCN2_0`, and `MPC_DBG_REG_LIST_DCN2_0`, which depend on visible `MPCC*`, `MPCC_OGAM*`, `MPC_OUT*`, and `MPC_OCSC_TEST_DEBUG_*` definitions.
- At runtime, the initialized register tables guide MMIO reads/writes for color processing, blending/composition, OPP formatting, CRC/performance counters, backlight/ABM, DSC routing, and ODM input configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its macro values become constants embedded into compiled DCN 2.1 display code. If a consumer references one of these macros, the final register address is derived from the offset plus the segment selected by `_BASE_IDX`.
- Hardware state affected by consumers includes color LUT programming, gamma/shaper/3D LUT state, MPCC composition and alpha/gain state, MPC output mux and color conversion, OPP formatter/dither/clamp/420/422 state, test pattern generation, CRC capture, performance counters, ABM PWM state, DSC forwarding, and ODM input configuration.
- All paired base-index values in this chunk are `2`, so consumers assume these registers live in the DCN segment selected by `BASE(2)`/`DMU_BASE__INST0_SEG2` in the DCN 2.1 address calculation path.

## Dependencies

- The header depends on the broader generated register map convention where every `mmREGISTER` offset must have a matching `mmREGISTER_BASE_IDX`.
- Consumers include at least `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`, DCN 2.1 GPIO translation/factory code, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`.
- Bit-field masks and shifts are not defined here; they are provided by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`.
- Address calculation depends on base-address data such as `renoir_ip_offset.h` and the `BASE`, `SRI`, `SRII`, `SRIR`, and related macros in DCN resource/IRQ/DMUB code.
- Higher-level hardware object headers bind these symbols into typed register tables, especially OPP headers under `display/dc/opp/`, MPC headers under `display/dc/mpc/`, and OPTC/ODM-related resource code outside this chunk.

## Risks And Invariants

- The source appears generated. Manual edits are high risk because consumers rely on exact spelling patterns such as `mm` + block + instance + register name + `_BASE_IDX`.
- Register/base-index pairs must remain aligned one-to-one. Missing or mismatched `_BASE_IDX` macros would break macro expansion or compute an address in the wrong segment.
- Instance numbering is structurally important. MPCC and MPCC_OGAM cover instances 0-7, while OPP/FMT/DPG/OPPBUF/pipe/DSCRM cover instances 0-5 in this visible range; changing counts or instance order would desynchronize resource-table construction.
- The chunk contains repeated register families with predictable per-instance offsets. Copy/paste or generator errors in one instance can silently redirect MMIO to the wrong hardware register while still compiling.
- The `MPC_OCSC_TEST_DEBUG_DATA` pair appears in reverse order relative to most pairs: `_BASE_IDX` is defined before the offset macro. This is still valid for preprocessing, but any parser that assumes offset then base-index ordering may mis-handle it.
- Offset values are DCN-version-specific. Similar symbol names exist in other DCN/DCE headers with different offsets or base indices, so including the wrong generation's header would compile but target different hardware.

## Unresolved Cross-Chunk References

- The `CM3` block begins before line 5238; the degamma control, LUT index/data/write-enable, and blue-channel RAM A end entries immediately preceding this chunk are outside the requested range.
- The `ODM3` block continues after line 7886 with `OPTC_MEMORY_CONFIG`, `OPTC_INPUT_SPARE_REGISTER`, and later ODM instances. This chunk therefore does not show the complete ODM register family.
- The bit meanings for all visible registers are unresolved here and must be read from `dcn_2_1_0_sh_mask.h` and hardware object mask/shift lists.
- The final MMIO addresses are not derivable from this chunk alone because the segment base selected by `_BASE_IDX == 2` is defined in IP-offset/base headers and resource macros outside this range.
- Runtime sequencing rules, locking requirements, and valid programming values for CM, MPC/MPCC, OPP, DSCRM, and ODM registers are implemented in display core code outside this generated offset header.
