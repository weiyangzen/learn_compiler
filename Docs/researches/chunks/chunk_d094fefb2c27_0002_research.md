# Chunk Research: chunk_d094fefb2c27_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`  
Line range: 2772-5325

## Scope Summary

This chunk is a generated AMD DCN 1.0 register-offset header slice. It contains preprocessor `#define` constants only; there are no C functions, structs, enums, or executable statements. The macros map display-controller register symbolic names to numeric MMIO/register offsets and pair every visible register macro with a `<name>_BASE_IDX` macro, almost always value `2` in this range.

The chunk begins in the middle of the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` address block, covering the tail of `HUBPREQ1` timing/prefetch/memory-power registers. It then covers complete register blocks for HUBP/HUBPREQ/HUBPRET/CURSOR/performance-monitor instances 2 and 3, followed by DPP instances 0 through 3. The DPP coverage includes DPP top control, CNVC configuration and cursor color conversion, DSCL scaler control, CM color-management blocks, and DPP perfmon blocks. The range ends inside the DPP3 `CM3` color-management register block.

There are 1206 non-`_BASE_IDX` register constants visible in this slice, from `mmHUBPREQ1_PREFETCH_SETTINS` at `0x067e` through `mmCM3_CM_CMOUT_CONTROL` at `0x1081`.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace consumed by AMDGPU display code and generated register-access tables:

- Register offset macros use the form `mm<INSTANCE>_<REGISTER>` and expand to hexadecimal register indices, for example `mmHUBPREQ2_DCSURF_SURFACE_PITCH`, `mmDSCL1_SCL_COEF_RAM_SELECT`, and `mmCM2_CM_RGAM_LUT_DATA`.
- Base-index companion macros use the form `mm<INSTANCE>_<REGISTER>_BASE_IDX` and expand to a small integer selector. All visible companion macros in this chunk use `2`, matching the DCN display register base index used by these blocks.
- Address-block comments provide the hardware grouping and the per-instance base address used by the generator, for example DCBUBP instances at `0x310`, `0x620`, and `0x930`, DPP instances at `0x0`, `0x46c`, `0x8d8`, and `0xd44`, and per-block perfmon bases such as `0x3530`, `0x399c`, and `0x3e08`.

Important macro families in this chunk:

- `HUBPREQ1` tail: prefetch settings, chroma prefetch settings, vblank/nominal timing parameters, per-line delivery, cursor settings, ref-to-pixel-frequency ratio, and HUBPREQ memory power control/status.
- `HUBP2` and `HUBP3`: surface configuration, address/tiling configuration, primary/secondary viewport start and dimensions for luma/chroma, request-size configuration, control, clock control, VM page config, debug, and measurement-window controls.
- `HUBPREQ2` and `HUBPREQ3`: surface pitch, primary/secondary luma and chroma addresses, metadata addresses, flip/frame-pacing/in-use registers, TTU/QoS controls, DCN VM aperture/context/TLB controls, blank/destination/scaler timing, prefetch/vblank/nominal parameters, per-line delivery, cursor settings, ref-clock conversion, and memory power control/status.
- `HUBPRET1` through `HUBPRET3`: HUBPRET control, memory power control/status, read-line control/value/status, and interrupt registers.
- `CURSOR1` through `CURSOR3`: cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, and cursor memory power control/status.
- `DC_PERFMON9` through `DC_PERFMON14`: performance counter control/state, perfmon control, current-value, high, and low registers attached to HUBP and DPP blocks.
- `DPP_TOP0` through `DPP_TOP3`: DPP control, required-opportunistic-clock, clock control, DPP debug, debug bus, and host-read control.
- `CNVC_CFG0` through `CNVC_CFG3`: surface pixel format, alpha control, format-control, clamp, component bit depth, color-space conversion mode, and color-key red/green/blue registers.
- `CNVC_CUR0` through `CNVC_CUR3`: cursor0 control, color0, color1, and FP scale/bias registers.
- `DSCL0` through `DSCL3`: scaler coefficient RAM selection/tap/data, mode, tap control, viewport/recout geometry, manual ratio/init controls, horizontal and vertical filter scale/initial phase, autoscale, debug, secondary viewport/recout and manual controls, and output-buffer memory power control.
- `CM0` through visible `CM3`: color-management pipeline control, alpha/LUT memory power, test/debug, input CSC, gamut remap, output CSC, bias/scale, degamma LUT and piecewise RAM A/B controls, regamma LUT and piecewise RAM A/B controls, HDR multiplier coefficient, range clamps, denorm, and CM output control. `CM3` continues beyond this chunk.

## Control Flow

There is no runtime control flow in this header slice. The only processing model is compile-time macro substitution:

1. A source file includes `dcn_1_0_offset.h`, normally along with matching mask/shift headers and local register-list macros.
2. Register-table or register-access macros reference these `mm...` names to produce a register offset and the matching `_BASE_IDX` value.
3. AMDGPU/DCN register helpers combine the symbolic offset with the selected base index and device-specific register access path to read or write hardware state.

The ordering in the file is still semantically useful. Macros are grouped by generated `addressBlock` comments, and repeated instances follow the hardware pipeline order: DCBUBP/HUBP resources first, then DPP resources by instance. Numeric offsets generally increase within a block and across instances, with gaps for reserved or out-of-scope registers.

## State and Data Structures

This chunk defines constants, not mutable state. The hardware state represented by these constants includes:

- HUBP/HUBPREQ surface-fetch state: framebuffer and metadata addresses, pitch, tiling, viewport geometry, VM aperture and page-table configuration, TTU/QoS watermarks, flip state, in-use addresses, blank/destination/scaler timing, and memory power status.
- HUBPRET line-read state: read-line controls, read-line values, status, interrupts, and local memory power state.
- Cursor fetch state: cursor image address, size, position, hot spot, stereo control, destination offset, and cursor-local memory power state.
- DPP top and CNVC state: DPP enable/control/debug/clocking state, input pixel format, alpha behavior, clamping, component depth, CSC mode, color-key channels, and cursor color conversion values.
- DSCL scaler state: coefficient RAM programming, mode/tap selection, viewport/recout rectangles, scale ratios, initial phase, autoscale, debug, and output-buffer power status.
- CM color-management state: input/output CSC matrices, gamut remap matrix, bias/scale, degamma/regamma LUT index/data/write masks, piecewise curve RAM A/B segments and regions, HDR multiplier, range clamp, denormalization, output control, and memory power/debug state where the complete CM block is visible.
- Perfmon state: counter controls, state, current value, high/low counter values, and miscellaneous current-value interrupt state.

The macro naming encodes hardware instances. `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR2`, `DSCL2`, `CM2`, and related `DPP_TOP2`/`CNVC_*2` macros describe one pipeline instance; the same pattern repeats for other instance numbers.

## Dependencies

This header slice depends on the outer include guard and license/header context defined at the top of `dcn_1_0_offset.h`. It also depends on consumers knowing the semantics of the generated macro naming convention.

Practical consumers usually pair these offsets with:

- Matching DCN 1.0 mask/shift headers, which define field-level bit positions for the same register names.
- AMDGPU/DC display register access macros and tables that concatenate or list `mm...` names and `_BASE_IDX` names.
- Hardware generation code or hand-maintained register lists that assume a register macro and its `_BASE_IDX` companion both exist.
- The rest of this oversized offset header, because this chunk starts and ends inside larger address-block sequences.

No symbols in this chunk call external functions or include other headers directly.

## Risks and Edge Cases

- The chunk is generated data. Manual edits are risky because a single wrong hex offset or base index can route display programming to the wrong register.
- The file contains spelling as generated from hardware names, including `PREFETCH_SETTINS` and `CURSOR_SETTINS`. Consumers may depend on those exact misspellings, so correcting them locally would be an ABI/source-compatibility break for register macros.
- The range starts mid-block at `HUBPREQ1`; a reader using only this chunk will miss earlier `HUBPREQ1` address, pitch, surface, VM, blank, and destination macros.
- The range ends mid-block at `CM3`; a reader using only this chunk will miss the following `CM3` random seed, memory power, and test-debug macros.
- Repeated instance blocks are similar but not interchangeable. Perfmon numbering is not equal to DPP/HUBP instance numbering: for example HUBP1 perfmon is `DC_PERFMON9`, DPP0 perfmon is `DC_PERFMON12`, and DPP2 perfmon is `DC_PERFMON14`.
- Numeric gaps are visible between some adjacent macro groups. Those gaps likely represent reserved or separately generated registers; code should not infer contiguous ranges unless a hardware table explicitly says so.
- Because all visible `_BASE_IDX` values are `2`, accidental use of a macro from another header generation or ASIC family might compile but target an incompatible register layout.

## Unresolved Cross-Chunk References

- Lines before 2772 contain the start of `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` at line 2644 and the earlier `HUBPREQ1`/`HUBP1` register offsets. This chunk only captures the tail beginning at `mmHUBPREQ1_PREFETCH_SETTINS`.
- Lines after 5325 continue the `dce_dc_dpp3_dispdec_cm_dispdec` block with `mmCM3_CM_CMOUT_RANDOM_SEEDS`, `mmCM3_CM_MEM_PWR_CTRL`, `mmCM3_CM_MEM_PWR_STATUS`, `mmCM3_CM_TEST_DEBUG_INDEX`, and `mmCM3_CM_TEST_DEBUG_DATA`.
- Field masks, shifts, enumerated values, and access semantics for every register named here are outside this file or in separate generated headers.
- Higher-level DCN code that builds register tables from these macros is outside this chunk; the exact consumer list must be resolved by searching for individual macro names such as `mmHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `mmDSCL0_SCL_MODE`, or `mmCM3_CM_RGAM_CONTROL`.
- ASIC-family compatibility is not determined here. This file is specifically `dcn_1_0_offset.h`; related DCN versions may define the same symbolic names with different offsets, missing entries, or different instance counts.
