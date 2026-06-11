## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

This chunk is a generated-style AMD DCN 3.5.1 register offset header. It defines preprocessor constants mapping named display-engine registers to numeric offsets, plus matching `_BASE_IDX` constants that identify the register base/aperture group. There are no functions, structs, control flow, or runtime logic visible here.

Important visible register groups include:

- `PWRSEQ0/1`: panel power sequencing, GPIO power sequence control, backlight PWM control, delay/reference divider registers.
- `DSC_TOP`, `DSCCIF`, `DSCC` instances `0..3`: Display Stream Compression control, PPS configuration registers `DSCC*_DSCC_PPS_CONFIG0..22`, status, interrupt, memory power, error/statistics, and rate-buffer fullness registers.
- `DC_PERFMON19..22` and `DC_PERFMON3`: display performance counter/control/status registers tied to DSC and writeback blocks.
- `DWB`: display writeback top-level control, flow/window/source sizing, CRC, overflow, reset, host read, memory power, and output control.
- `DWB` color pipeline: HDR multiplier, gamut remap matrices, output gamma LUT/index/data/control, RAM A/B region/start/end/offset registers.
- `DCHVM`: display HVM/RIOMMU-related control, clock, memory, and status registers.
- HPO DisplayPort blocks:
  - `DP_STREAM_ENC0..3`
  - `APG0..3`
  - `DME6..9`
  - `VPG6..9`
  - `DP_SYM32_ENC0..3`
  - `DP_LINK_ENC0..1`
  - `DP_DPHY_SYM320..321`
- `MPC/MPCC`: multi-plane composition blocks, including `MPCC0..3`, per-MPCC top/bottom selection, OPP routing, gains, background color, memory power, status.
- `MPCC_OGAM0..3`: per-MPCC output gamma and gamut remap register sets.
- `MPC` config begins near the end with clock/reset/CRC/perfmon/bypass background registers; the chunk ends mid-definition at `regMPC_BYPASS_BG_GB`.

Dependencies are implicit C preprocessor consumers: AMDGPU/DC display code can include this header and use these names in register tables or register access macros. The visible `_BASE_IDX` values are mostly `2` for display decoder/DCN blocks and `3` for MPC/MPCC blocks, so consumers must pair offsets with the correct base index.

Integration role: this file is hardware ABI data for the AMD display driver. The symbolic names decouple driver code from raw register numbers while preserving exact ASIC-specific offsets. The repeated instance naming pattern lets common display code address multiple DSC, DP, VPG, APG, DME, MPCC, and OGAM instances by selecting the appropriate macro set.

Risks and notes:

- This appears generated; manual edits are risky because any offset or base-index error can program the wrong hardware register.
- `regAPG1_APG_PACKET_CONTROL` is defined twice with the same value `0x3707` in this chunk. It is harmless if identical, but it is still a duplicate macro definition and may produce warnings depending on compiler settings.
- The chunk starts and ends mid-file, so include guards, license text, earlier/later register definitions, and related mask/shift headers are not visible.
- The file exposes offsets only, not bit fields. Correct usage likely requires companion mask/shift headers or register accessor definitions elsewhere.
- Study pattern: each hardware block is introduced by `// addressBlock` and `// base address`, followed by `reg...` and `reg..._BASE_IDX` pairs. The numeric offsets are the key ABI surface; the comments help map logical display subblocks to hardware address blocks.
