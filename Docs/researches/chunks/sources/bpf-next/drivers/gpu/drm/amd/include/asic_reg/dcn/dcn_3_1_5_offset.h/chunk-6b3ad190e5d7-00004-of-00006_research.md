## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

This chunk is a generated-style C header containing AMD DCN 3.1.5 MMIO register offset macros. It has no executable logic, types, functions, or includes in the visible range; its purpose is to provide symbolic register addresses plus matching `_BASE_IDX` selectors for display driver code that reads/writes hardware registers.

Important visible register groups:

- `regABM1_*`, `regABM2_*`, `regABM3_*`: Adaptive Backlight Management / PWM and histogram/luma registers. These include ambient/user/target/current backlight levels, duty cycles, ABM control, ACE thresholds/slopes, histogram bin controls, `HG_RESULT_1..24`, and `BL_MASTER_LOCK`. These use `_BASE_IDX 3`.
- `regDPG0..3_*`: display pattern generator controls, dimensions, colors, offset segment, status.
- `regFMT0..3_*`: output formatter clamp, dynamic expansion, bit depth, dither seeds, 4:2:0/4:2:2 controls.
- `regOPPBUF0..3_*`, `regOPP_PIPE0..3_*`, `regOPP_PIPE_CRC0..3_*`: output pixel processor buffer, pipe control, and CRC capture/result registers.
- `regDSCRM0..2_DSCRM_DSC_FORWARD_CONFIG`: DSC forwarding configuration.
- `regOPP_TOP_CLK_CONTROL`, `regOPP_ABM_CONTROL`: top-level OPP/ABM control.
- `regDC_PERFMON16_*`, `regDC_PERFMON17_*`: display perf counter/perfmon control and counter value registers.
- `regODM0..3_*`: OPTC input/global/data format/width/memory configuration for ODM paths.
- `regOTG0..3_*`: timing generator registers for horizontal/vertical totals, sync, trigger, status, CRC, interrupts, update locks, DRR, GSL, DSC start, and spare registers.
- `regHPD0..4_*`: hot-plug-detect status/control/filter registers.
- `regDP0..2_*`: DisplayPort link, stream, DPHY, secondary packet/audio, MST/MSE, DSC, ALPM, GSP, and metadata registers. `DP2` is only partially visible.
- `regDIG0..2_*`: digital encoder / HDMI / TMDS control, packet, ACR, audio, CRC, and disable/version registers. `DIG2` is truncated at the end of the chunk.

Integration role: these macros are hardware ABI constants. Driver code can combine a `reg...` offset with its `_BASE_IDX` to access the correct register aperture/base for DCN display blocks. Most visible non-ABM blocks use `_BASE_IDX 2`; ABM blocks in this range use `_BASE_IDX 3`.

Risks: editing these values manually is high risk because a single wrong offset or base index can redirect MMIO to the wrong hardware register. The repeated instance blocks have predictable-looking strides, but there are intentional gaps and ordering differences, so consumers should not derive addresses unless existing code explicitly does so. This chunk starts mid-definition and ends mid-definition, so completeness cannot be assessed from this view alone.

Study notes: treat this file as register-map data, not driver behavior. The most useful reading strategy is by hardware block prefix: ABM for backlight/histogram behavior, OPP/FMT/OTG for display pipeline timing/output, DIO/DP/DIG/HPD for connector/link handling, and PERFMON for instrumentation.
