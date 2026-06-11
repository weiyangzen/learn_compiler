## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial view of an AMDGPU DCN 3.5.1 ASIC register-offset header. This chunk is almost entirely `#define` constants mapping symbolic register names to hex offsets, plus paired `_BASE_IDX` constants, all visible `_BASE_IDX` values being `2`.

Purpose: provide compile-time register identifiers for display hardware blocks in AMD DCN 3.5.1. Driver code can refer to stable symbolic names such as `regOTG0_OTG_CONTROL` or `regDP_AUX0_AUX_CONTROL` instead of hard-coded numeric MMIO offsets.

Important visible register groups:

- DPP2/DPP3 display pipe blocks:
  - `CNVC_CFG2/3_*`: pixel format conversion, color keying, alpha LUT, pre-CSC matrices, degamma/realpha/dealpha.
  - `CNVC_CUR2/3_*`: cursor control and cursor color/scale-bias registers.
  - `DSCL2/3_*`: scaler coefficients, filter ratios/init values, recout/MPC size, line buffer, memory power, output buffer.
  - `CM2/3_*`: color management, post-CSC, gamut remap, bias, gamma correction LUT/RAM A/B regions, HDR multiplier, memory power, debug index/data.
  - `DPP_TOP3_*`: DPP control, soft reset, CRC, host read control.
- OPP/output pipeline blocks for instances 0-3:
  - `FMT0..3_*`: clamp, dynamic expansion, bit depth, dither seeds, 4:2:0/4:2:2 controls.
  - `DPG0..3_*`: display pattern generator controls, dimensions, colors, status.
  - `OPPBUF0..3_*`, `OPP_PIPE0..3_*`, `OPP_PIPE_CRC0..3_*`: output buffer, pipe control, CRC masks/results.
  - `DSCRM0..3_DSCRM_DSC_FORWARD_CONFIG`: DSC remap/forward configuration.
- OPTC/ODM/OTG blocks:
  - `ODM0..3_OPTC_*`: input global/data format/width/clock/memory configuration.
  - `OTG0..3_*`: timing generator totals, blank/sync timing, interrupts, frame/status counters, CRC windows/data, global sync, DRR, DSC start, update status.
  - `OPTC_MISC_*`: GSL source, DLPC/clock, ODM memory power/status, spare register.
- DIO/link-side blocks:
  - `DC_I2C_*`: I2C/DDC control, arbitration, speed/setup per DDC channel, transactions, EDID detection.
  - `DIO_*`: DCN status, scratch registers, link controls A-F, memory/clock/power, PSP interrupt status/clear.
  - `HPD0..4_*`: hotplug-detect interrupt/control/filter registers.
  - `DP_AUX0..4_*`: DisplayPort AUX control/status/data, DPHY TX/RX control/status, GTC sync, PHY wake control.
- Perf monitors:
  - `DC_PERFMON13`, `14`, `16`, `17`, `18` expose common counter control/state/value high/low registers for different display sub-blocks.

Dependencies are purely preprocessor-level: this header likely depends on consumers including it alongside matching mask/shift headers and register-access macros. No functions, structs, enums, includes, or executable logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling-relevant because the numeric offsets are hardware contract data. Register-access tables and macros in the AMD display driver will compose these `reg*` constants with field masks/shifts to program display planes, color pipelines, timing generators, AUX/I2C, HPD, CRC, and perf counters.

Risks:

- Offsets must exactly match DCN 3.5.1 hardware; a wrong value can program the wrong MMIO register.
- The chunk begins mid-definition (`0x0fb0` before `regCNVC_CFG2_COLOR_KEYER_GREEN_BASE_IDX`), so full context and header guards are not visible.
- Many register families are repeated per instance with regular spacing, but consumers should not derive missing offsets unless the full generated header confirms them.
- Some names preserve apparent hardware spelling, e.g. `DRR_CONTOL2`; correcting such spelling would likely break existing generated-name consumers.

Study notes: read this as generated register map data, not handwritten driver logic. The meaningful structure is in the addressBlock comments and symbol prefixes: `DPP`, `CNVC`, `DSCL`, `CM`, `OPP`, `ODM`, `OTG`, `DIO`, `HPD`, and `DP_AUX` identify the display pipeline stage being controlled.
