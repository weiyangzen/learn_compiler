# Chunk Research: chunk_82fa33e637ce_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 30321-32785

## Scope

This chunk is a generated AMD DCN 4.2.0 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no C functions, structs, branches, loops, calls, locks, allocations, or direct register reads/writes in this range.

The range starts inside the `CM3_CM_GAMCOR_RAMB_REGION_4_5` register definition, continues through the rest of visible CM3 gamma-correction RAMB region and histogram fields, then covers DPP3 performance-monitor fields, DCOH AUX/HPD/mux/top fields, OPP formatter/pattern/buffer/pipe/CRC instance 0, all formatter instance 1 fields, and the beginning of DPG instance 1 through the first two shifts of `DPG1_DPG_COLOUR_B_CB`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Register fields are represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with hardware fields that already include `MASK` producing doubled names in other parts of this generated file.
- `CM3_CM_GAMCOR_RAMB_REGION_*` covers the tail of gamma-correction RAMB region 4/5 and complete visible region pairs 6/7 through 32/33. Each complete pair exposes LUT offset and number-of-segments fields for two adjacent regions, using low and high half-register bit positions.
- `CM3_CM_HDR_MULT_COEF`, `CM3_CM_MEM_PWR_CTRL`, `CM3_CM_MEM_PWR_STATUS`, `CM3_CM_DEALPHA`, `CM3_CM_COEF_FORMAT`, `CM3_CM_TEST_DEBUG_INDEX`, and `CM3_CM_TEST_DEBUG_DATA` expose CM3 HDR multiplier, GAMCOR/HIST memory power force/disable/status, dealpha enable/blend controls, coefficient format selectors, and test debug index/data access.
- `CM3_CM_HIST_*` exposes CM3 histogram configuration and readout. Fields include channel/source selection, per-channel crossbar selection, histogram format and read-channel mask, scale/coefficient/bias values, lock/index/data registers, ready/overflow/skipped/incomplete/current status flags, buffer-in-use state, skipped-frame count, and ready interrupt status/ack/enable.
- `DC_PERFMON13_*` describes the DPP3 display performance monitor. The register fields cover counter event/value/control selection, increment and run-enable modes, count-off and restart control, counter active state, secondary counter selectors, counted value type, hardware stop sources, per-counter state selection/status for counters 0-7, perfmon global state/report/count-off interrupt control, clock/run start/stop control, per-counter interrupt status/ack, and high/low count readback.
- `DP_AUX0_*` through `DP_AUX4_*` define five DP AUX controller instances with the same layout. Each instance includes control/reset/HPD selection/test mode, software transaction control, AUX register arbitration against DMCU/software users, interrupt ack/status/mask bits, software and link-service status/error summaries, indexed software and link-service data access, DPHY TX/RX timing controls and status, and PHY wake request/status fields.
- `HPD0_*` through `HPD4_*` define hot-plug-detect instances. The fields expose sense/status and delayed sense, HPD and HPD RX interrupt status/control/ack/enable/polarity, HPD enable and timers, fast-train AUX/delay controls, and connect/disconnect toggle-filter delays.
- `DPIA_MUX0_*` through `DPIA_MUX5_*` each provide a DPIA mux control register with enable/reset/reset-done, encoder type selection, and DIG/HPO DP source selection.
- `PHY_MUX0_*` through `PHY_MUX4_*` each provide HPO DP/HDMI encoder selection, encoder type selection, and a port type register.
- `DCOH_TOP_CLOCK_CONTROL`, `DCOH_DCN_STATUS`, and `DCOH_TOP_SPARE` expose DCOH top-level clock gating controls, DCN active status, and a spare register field.
- `FMT0_*` and `FMT1_*` expose formatter instances 0 and 1. Each instance includes RGB clamp lower/upper values, dynamic expansion control, pixel encoding and subsampling controls, spatial/temporal dithering and truncation controls, random seeds and color offsets, clamp enable/color format, side-by-side stereo width, 4:2:0 map-memory power state, and 4:2:2 edge handling.
- `DPG0_*` describes a complete display pattern generator instance: enable/mode/dynamic range/bit depth/resolution/field polarity, ramp offset and increments, active dimensions, two colors for R/Cr, G/Y, and B/Cb, segment offset/width, and double-buffer pending status.
- `OPPBUF0_*` describes output pixel processor buffer instance 0: active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending, 3D vactive spacing, dummy RGB data, and padded segment pixels.
- `OPP_PIPE0_OPP_PIPE_CONTROL` exposes OPP pipe clock enable/on status and digital bypass enable. `OPP_PIPE_CRC0_*` exposes OPP pipe CRC enable/mode/source/pixel/stereo/interlace controls, one-shot pending status, CRC mask, and A/R/G/B/C result readback fields.
- `DPG1_*` begins near the end of this chunk. The visible part includes control, ramp, dimensions, R/Cr and G/Y color pairs, and only the shift definitions for B/Cb color pair fields before the chunk stops.

## Control Flow and Programming Model

This chunk has no executable control flow. Its programming model is implied by the bit-field names and by how AMDGPU display code normally consumes generated register headers:

- Callers combine companion register address macros with these shift/mask constants in register read/modify/write helpers.
- Configuration fields and status fields often share a register; consumers must preserve unrelated bits when updating a single field.
- CM3 gamma and histogram fields imply a staged color-management flow: program GAMCOR RAMB region offsets/segment counts and related coefficients, control histogram source/channel/crossbar/format, lock or index histogram RAM access, then read data/status or service ready interrupts.
- Perfmon fields imply a configure-run-service-read sequence: select events and counted value types, enable counter/perfmon clock and run conditions, poll or acknowledge per-counter/count-off interrupt state, and read high/low counter values.
- AUX fields imply arbitration and transaction sequencing: request software ownership of AUX registers, program request data and transaction length, trigger software or link-service activity, poll done/error/status fields, acknowledge interrupts, then release or mark done with the arbiter.
- HPD fields imply interrupt-driven connector detection: enable sense and RX interrupts, configure polarity and filter timers, handle status and ack bits, and optionally use fast-training delay controls.
- Formatter, DPG, and OPPBUF fields expose double-buffer pending/status bits, implying writes are latched at hardware update boundaries rather than taking effect atomically at every MMIO write.
- CRC fields imply a configure-arm-read flow: choose source/pixel/stereo/interlace behavior, enable one-shot or continuous CRC capture, then read component result registers.

## State Represented

The macros describe hardware register layout, not software-owned state. Visible state categories include:

- CM3 color/gamma state: gamma-correction RAMB region LUT offsets and segment counts, HDR multiplier, GAMCOR and histogram memory power force/disable/state, dealpha mode, coefficient formats, test debug index/data, and histogram control/readback/status/interrupt state.
- DPP3 perfmon state: event selection, counter run and active status, counter state selectors, counted values, global perfmon state, interrupt status/ack bits, and count readback registers.
- DP AUX state for AUX0-AUX4: controller enable/reset state, HPD association, software transaction parameters, arbitration ownership and pending status, interrupt masks/acks/status, transaction reply/error state, indexed data registers, DPHY timing/receive/transmit state, and PHY wake request/ack/error state.
- HPD state for HPD0-HPD4: live and delayed sense, interrupt/RX interrupt status and ack/enable/polarity controls, detection timers, fast-train delay enables, and toggle-filter delays.
- DCOH routing and top state: DPIA mux reset/enable/source selection, PHY mux encoder/port selection, DCOH clock-gating controls, DCN active status, and top spare bits.
- OPP output state: formatter clamp/dither/truncation/encoding/subsampling/memory-power state, pattern-generator dimensions/colors/ramp/segment state, output-buffer segmentation/3D/dummy data state, OPP pipe clock/bypass state, and CRC configuration/result state.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and the generated AMD ASIC register naming convention. It must be paired with the matching DCN 4.2.0 register address and base-index headers so these masks and shifts can be applied to concrete MMIO offsets.

Expected consumers are AMDGPU Display Core register tables and helpers for DPP/CM, DCOH AUX and HPD handling, mux routing, OPP formatter/pattern/buffer/CRC setup, and display diagnostics/perfmon code. This chunk does not define enum meanings, legal selector values, reset defaults, units, access permissions, write-one-to-clear semantics, timing requirements, or required clock/power sequencing.

## Risks

- The range starts mid-register. Lines before 30321 contain the comment and several shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_4_5`, so this chunk alone cannot fully reconstruct that register.
- The range ends mid-register. It includes only `DPG1_DPG_COLOUR_B_CB__DPG_COLOUR0_B_CB__SHIFT` and `DPG1_DPG_COLOUR_B_CB__DPG_COLOUR1_B_CB__SHIFT`; the corresponding masks and later DPG1 registers continue after line 32785.
- These constants directly control MMIO bit placement. Any incorrect shift or mask, or use with the wrong instance address, can silently modify adjacent hardware fields.
- The AUX and HPD register groups contain adjacent status, ack, mask, enable, and error fields. Misinterpreting ack or clear semantics can drop interrupts, leave stale status set, or race connector/AUX transaction handling.
- Repeated instance families invite table drift or copy/paste mistakes. AUX0-AUX4, HPD0-HPD4, DPIA_MUX0-5, PHY_MUX0-4, FMT0/FMT1, and DPG0/partial DPG1 should be validated as generated families rather than hand-edited definitions.
- Multi-bit selector fields expose width and position only. Valid values for event selectors, AUX timing parameters, HPD timers, source selectors, encoder type selectors, pixel encodings, dither modes, color formats, CRC modes, and DPG modes must come from hardware documentation or driver enum/code context.
- High-bit masks such as `0x80000000L` and full-register result masks rely on unsigned MMIO handling. Signed arithmetic or unmasked shifts in callers could produce incorrect tests or writes.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `CM3_CM_GAMCOR_RAMB_REGION_4_5` definition and earlier CM3 GAMCOR RAMB region setup.
- Following lines are needed for the complete `DPG1_DPG_COLOUR_B_CB` masks and the rest of DPG1, OPPBUF1, and subsequent OPP instance definitions.
- Companion DCN 4.2.0 offset/base-index headers are required to bind these field definitions to register addresses.
- Driver source outside this header is required to determine legal field values, transaction ordering, interrupt clear behavior, double-buffer update boundaries, power/clock prerequisites, and register-table grouping.
- Adjacent chunks are needed to compare the repeated AUX/HPD/mux/FMT/DPG/OPP instance layouts and to understand whether this slice aligns with other generated DCN 4.2.0 register-family definitions.
