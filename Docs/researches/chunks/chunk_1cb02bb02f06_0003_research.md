# Chunk Research: chunk_1cb02bb02f06_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 5080-7598

## Scope

This chunk is a middle slice of the generated DCN 2.0.1 AMDGPU display register shift/mask header. It contains preprocessor constants only: `__SHIFT` and `_MASK` definitions for bit fields in memory-mapped DCN display registers. There are no functions, structs, variables, executable statements, or conditional compilation blocks in the requested range.

The range starts inside the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` field group, after that register group's first four shift macros were defined in the previous chunk. It ends immediately after the two visible macros for `DSCL2_SCL_HORZ_FILTER_SCALE_RATIO_C`; the next chunk continues with `DSCL2_SCL_HORZ_FILTER_INIT_C` and the rest of the DSCL2 block. The visible range contains 2,117 `#define` lines.

## APIs And Data Defined

- The chunk defines C preprocessor constants used by AMD display register-access helpers to pack, update, and extract individual register fields.
- Each field normally has a shift macro named `<register>__<field>__SHIFT` and a mask macro named `<register>__<field>_MASK`.
- Masks use long integer hex literals such as `0x00000001L`, `0x0007FFFFL`, `0x07F00000L`, or `0xFFFF0000L`; shifts use compact hex positions such as `0x0`, `0xc`, `0x10`, `0x18`, and `0x1c`.
- The visible macro families cover a tail of DPP0 color-management fields, a complete DPP1 top/CNVC/DSCL/CM field set, and the beginning of DPP2 top/CNVC/DSCL fields.

Major visible register-field surfaces are:

- `CM0_*` tail fields for blend-gamma RAM B regions, HDR multiplier, CM memory power control/status, dealpha enable, coefficient formats, shaper LUT programming, shaper RAM A/B region controls, 3D LUT programming, 3D LUT output normalization/offset/scale, and CM test-debug index/data.
- `DPP_TOP1_*` and `DPP_TOP2_*` fields for DPP clock control, soft reset, CRC values, CRC source/control/mask selection, and host-read rate control.
- `CNVC_CFG1_*` and `CNVC_CFG2_*` fields for surface pixel format, format expansion/conversion/bypass/clamping/update-pending, FP bias/scale channels, color-keyer control/ranges, and 2-bit alpha LUT entries.
- `CNVC_CUR1_*` and `CNVC_CUR2_*` fields for cursor enable/mode/pixel inversion/ROM/update-pending, cursor colors, and cursor FP scale/bias.
- `DSCL1_*` fields for scaler coefficient RAM selection/data, scaler mode, tap counts, boundary mode, 2-tap hardcode/sharp controls, manual replication, horizontal/vertical luma and chroma scale ratios/init values, black offset, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer format/control/counter, DSCL memory power control/status, and OBUF control/power.
- `CM1_*` fields for color-management control, input color-space conversion matrices, gamut-remap matrices, bias registers, de-gamma LUT/RAM A/B programming, blend-gamma LUT/RAM A/B programming, HDR multiplier, memory power, dealpha, coefficient formats, shaper LUT/RAM A/B programming, and 3D LUT programming/output scaling.
- Beginning of `DSCL2_*`, through `DSCL2_SCL_HORZ_FILTER_SCALE_RATIO_C`.

## Address Blocks

The generated comments identify these visible address blocks:

- Lines 5080-5647 continue the DPP0 CM block from an earlier address-block comment, covering the tail of `dce_dc_dpp0_dispdec_cm_dispdec`.
- Lines 5648-5712: `dce_dc_dpp1_dispdec_dpp_top_dispdec`, with DPP1 top-level clock/reset/CRC/host-read fields.
- Lines 5715-5787: `dce_dc_dpp1_dispdec_cnvc_cfg_dispdec`, with DPP1 converter configuration and color-keyer fields.
- Lines 5790-5816: `dce_dc_dpp1_dispdec_cnvc_cur_dispdec`, with DPP1 cursor converter fields.
- Lines 5819-6053: `dce_dc_dpp1_dispdec_dscl_dispdec`, with DPP1 scaler, line-buffer, memory power, and OBUF fields.
- Lines 6056-7356: `dce_dc_dpp1_dispdec_cm_dispdec`, the largest complete block in this chunk, with DPP1 color-management fields.
- Lines 7357-7421: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, beginning the DPP2 instance pattern.
- Lines 7424-7496: `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`.
- Lines 7499-7525: `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`.
- Lines 7528-7598: the start of `dce_dc_dpp2_dispdec_dscl_dispdec`.

## Control Flow

There is no direct control flow in this chunk. The macros become compile-time constants after inclusion by DCN 2.0.1 driver files. Runtime control flow exists in consumers that choose a DPP/CM/CNVC/DSCL instance and pass the matching shift/mask pair to register helper macros.

The repeated `0`, `1`, and `2` instance prefixes imply table-driven or macro-expanded setup elsewhere. For example, DPP resource construction can select DPP1 versus DPP2 register tables while using the same logical field names. Field update helpers then use the mask to preserve unrelated bits and the shift to position a new field value inside the 32-bit hardware register.

Programming flows implied by the fields include:

- CM LUT flows: select LUT/RAM bank, program index/data, enable write masks, poll or read config status, and then switch LUT modes.
- DSCL flows: program coefficient RAM tap selection/data, scaler modes, tap counts, scale ratios, init phases, recout/MPC sizes, memory power, and update/autocal bits.
- CNVC/cursor flows: set pixel formats, expansion/bypass/clamp/alpha behavior, color-key ranges, cursor mode/colors, and update-pending status.
- CRC/debug flows: configure DPP CRC sources and masks, read CRC value registers, or use CM test-debug index/data fields.

## State And Data Effects

- The header itself defines no storage and mutates no software state.
- The constants describe stateful hardware register fields. Consumers can use them to mutate display pipeline state in DPP0, DPP1, and DPP2 blocks.
- Many fields are control bits or small enums: enable/reset, bypass, power force/disable, LUT mode, RAM select, CRC source, pixel format, scaler mode, tap count, and update-pending/status.
- Matrix, bias, scale, LUT, endpoint, slope, and region fields are packed fixed-width numeric values. Common widths visible here include 1-bit enables, 2- to 4-bit selectors, 8-bit LUT/color entries, 14- to 19-bit coefficients or offsets, 24-bit fractional init values, and 27-bit scale ratios.
- Repeated RAM region registers pack two regions per 32-bit word. The first region commonly uses LUT offset bits `0:8` and segment count bits `12:14`; the second uses LUT offset bits `16:24` and segment count bits `28:30`.
- Memory power controls and statuses appear for CM, shaper, 3D LUT, DSCL sub-block memories, coefficient RAM, line buffers, alpha memories, and OBUF memories. Correct runtime sequencing depends on consumers respecting power state before programming dependent RAM-backed LUTs or scalers.

## Dependencies

- This generated mask/shift header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`, which supplies the matching register offsets and `_BASE_IDX` constants.
- Direct include sites visible in this repository include DCN 2.0.1 resource setup, IRQ service, and clock-manager code under `sources/linux/drivers/gpu/drm/amd/display/dc/.../dcn201/`.
- DPP color/scaler consumers commonly aggregate these fields through register-list and mask/shift-list macros in DPP headers, for example `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.h`.
- Register helper APIs outside this chunk provide the behavior that combines shifts and masks, such as field setting, field extraction, and read-modify-write updates. This chunk only supplies constants for those helpers.
- Correctness depends on the generated field names staying synchronized with offset headers, register-list macros, and the authoritative ASIC register database. There is no local type checking that a field belongs to the intended register.

## Risks And Invariants

- This chunk is not standalone: it starts mid-register-group and ends mid-address-block. Any merged analysis must account for the missing first half of `CM0_CM_BLNDGAM_RAMB_REGION_16_17` and the continuation of `DSCL2_*` fields after line 7598.
- The essential invariant is pairing: every usable field should have a correct `__SHIFT` and `_MASK` pair. At the chunk start, only the final three masks for `CM0_CM_BLNDGAM_RAMB_REGION_16_17` are visible because the earlier shifts and first mask are in the previous chunk.
- Another invariant is bit compatibility: mask values must correspond to the declared shift and expected field width. A stale mask or shift can silently program unrelated hardware bits.
- Repeated DPP instances must remain structurally aligned. `DPP_TOP1/CNVC_CFG1/CNVC_CUR1/DSCL1/CM1` and `DPP_TOP2/CNVC_CFG2/CNVC_CUR2/DSCL2` repeat earlier DPP0 patterns; accidental changes in one instance can misconfigure only one pipe and be hard to isolate.
- Several fields are status or pending bits, not ordinary writable data. Treating status masks such as `*_CONFIG_STATUS`, `*_UPDATE_PENDING`, memory power state, or current RAM select bits as normal control fields could create incorrect polling or read-modify-write behavior.
- LUT and RAM programming fields are sequencing-sensitive. Incorrect index/data/write-enable ordering, wrong RAM A/B selection, or power-disabled memory can cause bad color output or lost LUT writes.
- The file appears generated. Manual edits are high risk unless regenerated from the authoritative register definitions and compared against sibling offset and mask headers.

## Unresolved Cross-Chunk References

- Lines before 5080 contain the start of the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` group and earlier DPP0 CM fields, including de-gamma, blend-gamma RAM A, and the beginning of blend-gamma RAM B.
- Lines after 7598 contain the rest of the `dce_dc_dpp2_dispdec_dscl_dispdec` block, including `DSCL2_SCL_HORZ_FILTER_INIT_C`, vertical scaler fields, black offset, update/autocal, overscan, blanking, recout/MPC size, line-buffer, memory power, and OBUF fields.
- Later chunks are expected to continue DPP2 CM fields and additional DPP/MPC/OPP-style blocks; those are needed to confirm whether the DPP1 pattern repeats exactly for DPP2.
- Runtime sequencing for CM, CNVC, cursor, DSCL, CRC, memory power, and debug registers is outside this generated header. Consumers must be inspected to confirm lock/update ordering, polling, and instance selection.
- Reset values, legal enum values, and hardware side effects for each field are not present in this chunk. They must come from hardware documentation, generator metadata, or surrounding AMD display driver code.
