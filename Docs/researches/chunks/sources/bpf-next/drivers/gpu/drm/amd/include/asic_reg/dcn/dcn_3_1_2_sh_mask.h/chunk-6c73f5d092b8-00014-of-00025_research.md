## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.2 register bitfield header. It defines C preprocessor macros for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No functions, types, includes, or executable logic are visible here; the file is hardware register metadata for MMIO programming.

Important visible register groups:

- `OTG3_*`: timing generator fields for DRR, DSC start position, pipe update status, spare register, and request control.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_*`: output/display path source selection, timing sync, clock gating, and ODM memory power state/control fields.
- `DC_PERFMON17_*`: performance counter control/state/value fields, including event selection, run enable, interrupt status/ack, counter value high/low, and perfmon state.
- `HPD0_*` through `HPD4_*`: hot-plug-detect status/control/timing fields. The instances are structurally identical in this chunk.
- `DP0_*` and beginning of `DP1_*`: DisplayPort link, stream, DPHY, CRC, fast training, secondary data packet, MST/MSE, DSC, ALPM, metadata, and double-buffer status fields.
- `DIG0_*`: digital front/back-end, HDMI packet/control/status, TMDS, audio clock, CRC/test pattern, FIFO, and HDMI generic packet control fields.

The chunk contains only bit layout, not register addresses. The `// addressBlock:` comments group related register families such as `dce_dc_dio_hpd*`, `dce_dc_dio_dp*`, and `dce_dc_dio_dig0_dispdec`; address offsets must come from other unavailable definitions.

Dependencies are purely preprocessor-level: downstream AMDGPU/DC display code can include this header and combine these masks/shifts with register address macros and read/write helpers. The macros encode the hardware ABI: changing a shift or mask changes which physical register bits driver code reads or writes.

Risks and gotchas:

- The chunk begins mid-token (`ANGE`) and ends mid-definition, so this is a partial view and cannot establish file guards or complete DP1 coverage.
- Many masks use high bits, including `0x80000000L` and `0xFFFF0000L`; consumers need unsigned-safe handling when composing values.
- Fields named `*_MASK_MASK` are intentional-looking artifacts where the field itself is named `MASK`, not necessarily duplicate errors.
- Repeated HPD/DP instance blocks are easy to desynchronize if manually edited; this file should be treated as generated or spec-derived data.
- These macros are not values themselves. Correct use is mask/shift composition or extraction, e.g. write `(field << SHIFT) & MASK`.

Study note: read this file as a register dictionary. The useful mental model is “which hardware block, which register, which bit range,” not control flow. For DP/DIG work, compare the instance prefix (`DP0`, `DP1`, `DIG0`) first, then inspect packet/link/training/status subgroups.
