# Chunk Research: chunk_a5ae558db2fc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 7651-10232

## Scope

This chunk is a generated AMD DCN 3.1.5 register-offset header segment. It contains only preprocessor register offset definitions and matching `_BASE_IDX` definitions; there are no C functions, structs, enums, executable statements, includes, or conditional compilation blocks in the requested range.

The range begins in the middle of the `ABM0` block at `regABM0_DC_ABM1_HG_RESULT_7_BASE_IDX` and ends in the middle of the `DIG2` block at `regDIG2_HDMI_ACR_32_1`. Within the chunk there are 2,386 `#define` lines: 1,193 register address macros and 1,193 paired base-index macros.

## APIs And Exports

The exported surface is the macro namespace used by AMD display code to address hardware registers through generated register lists and access helpers.

- Every hardware register macro follows the form `reg<block>_<register_name>` and maps to a hexadecimal register offset.
- Every register has a paired `reg<block>_<register_name>_BASE_IDX` macro. In this chunk the ABM registers use base index `3`; OPP, OPTC, DIO, DP, DIG, HPD, perfmon, and related display output registers use base index `2`.
- The chunk covers repeated instance families for output/post-processing and display I/O blocks: `ABM0` tail, complete `ABM1` through `ABM3`, `DPG0` through `DPG3`, `FMT0` through `FMT3`, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE0` through `OPP_PIPE3`, `ODM0` through `ODM3`, `OTG0` through `OTG3`, `HPD0` through `HPD4`, `DP0` through `DP2`, complete `DIG0` and `DIG1`, and a partial `DIG2` block.
- These macros are not callable APIs, but they are compile-time constants that become part of the register-access ABI between AMD DC driver code and the DCN 3.1.5 register map.

## Register Families In This Chunk

- `ABM0` tail, lines 7651-7687: final histogram result and backlight master-lock definitions for adaptive backlight management instance 0. The chunk starts after the corresponding address block header and after earlier `ABM0` definitions.
- `ABM1`, lines 7690-7811, base address `0x104`: ambient/user/target/current backlight PWM levels, ABM control, IPCSC coefficient selection, ACE offset/slope and thresholds, luma statistics, histogram shift indices, histogram results 1-24, and backlight master lock.
- `ABM2`, lines 7814-7935, base address `0x208`: same ABM register pattern as `ABM1`, with offsets shifted to the ABM2 instance range.
- `ABM3`, lines 7938-8059, base address `0x30c`: same ABM register pattern as `ABM1` and `ABM2`, shifted to the ABM3 instance range.
- `DPG0` through `DPG3`, lines 8062-8079, 8144-8161, 8226-8243, and 8308-8325: display pipeline generator control, status, and test/debug color pattern registers.
- `FMT0` through `FMT3`, lines 8082-8109, 8164-8191, 8246-8273, and 8328-8355: formatter clamp, dynamic expansion, bit depth, CRC, debug, 420/422, and control registers.
- `OPPBUF0` through `OPPBUF3`, lines 8112-8121, 8194-8203, 8276-8285, and 8358-8367: output pixel processor buffer control and status registers.
- `OPP_PIPE0` through `OPP_PIPE3` and CRC blocks, lines 8124-8141, 8206-8223, 8288-8305, and 8370-8387: OPP pipe control and output CRC controls/results for four output processor instances.
- `DSCRM0` through `DSCRM2`, lines 8390-8405: DSC forward configuration registers.
- OPP top/misc, lines 8408-8413: `OPP_PIPE_CONTROL`, OPP power control, debug bits, and ABM control.
- DC perfmon blocks, lines 8416-8435 and 9384-9403: `DC_PERFMON16` and `DC_PERFMON17` counter/control high/low registers.
- `ODM0` through `ODM3`, lines 8438-8515: OPTC input global control, start/end, memory power, CRTC selection, and spare registers for four output data merger instances.
- `OTG0` through `OTG3`, lines 8518-9363: timing generator definitions for four instances. Each instance includes horizontal/vertical totals, blanking and sync controls, trigger controls, forced counts, static screen/event controls, clock controls, vertical update controls, global swap locks, stereo controls, double-buffer status, CRC controls/results, state machines, vertical-count interrupt controls, 3D structure, test pattern controls, dithering, DMCU events, watchdog, and spare registers.
- OPTC misc, lines 9366-9381: DWB/GSL/OPTC/ODM source select, clock/memory power, and misc spare registers.
- `HPD0` through `HPD4`, lines 9406-9473: hot-plug-detect interrupt status/control, RX interrupt timer, and toggle filter controls.
- `DP0`, `DP1`, and `DP2`, lines 9476-9633, 9744-9901, and 10012-10169: DisplayPort link, pixel format, MSA, stream control, DPHY controls, training patterns, CRC, secondary packet/audio metadata, MSE/SAT/MST-related status, DSC, ALPM, GSP packet controls, and DB status.
- `DIG0` and `DIG1`, lines 9636-9741 and 9904-10009: digital front-end/output CRC/test-pattern registers, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, audio clock regeneration registers, AFMT, DIG back-end controls, TMDS controls, and force-disable control.
- `DIG2` partial, lines 10172-10232: digital front-end and HDMI packet/control definitions through `regDIG2_HDMI_ACR_32_1`. The rest of the `DIG2` HDMI/AFMT/TMDS block is outside this chunk.

## Control Flow

There is no runtime control flow. The file participates in compile-time symbol expansion only. Downstream AMD display code includes this header, combines these constants with field-mask and field-shift headers, and passes the resulting addresses to register read/write macros or generated register tables.

The logical "flow" visible in the data is sequential hardware block enumeration:

1. Finish ABM instance 0.
2. Emit full ABM instances 1-3.
3. Emit OPP/formatter/output-buffer/CRC blocks for instances 0-3.
4. Emit shared OPP/OPTC/perfmon/misc registers.
5. Emit timing generator instances 0-3.
6. Emit hot-plug detect instances 0-4.
7. Emit DisplayPort and digital encoder register groups for links 0-2, with the final digital encoder group truncated by the chunk boundary.

## State

The chunk defines hardware state locations rather than software-owned state. The main state categories are:

- Backlight and ABM state: PWM levels, ABM target/current/final duty cycle, ACE coefficients, luma statistics, histogram-gathering result registers, and master locks.
- Output processing state: formatter clamp/depth/CRC controls, OPP buffer status, pipe control, DSC routing, and OPP top-level power/debug controls.
- Timing generator state: horizontal/vertical timing parameters, vertical-total min/max/mid/control, trigger generation, frame counters, update locks, CRC state, global swap locks, stereo timing, test pattern generator state, dithering, watchdog, and DMCU event controls.
- Link and encoder state: HPD interrupt/filter state, DP link/video/DPHY/training/secondary packet/DSC/GSP state, and DIG/HDMI/TMDS/AFMT packet state.

The numeric base indices indicate which register aperture/base table downstream accessors should use. A mismatch between a register offset and its `_BASE_IDX` would route reads/writes to the wrong register space.

## Dependencies

- This header depends on the larger generated DCN 3.1.5 ASIC register ecosystem. Adjacent generated headers typically provide masks and shifts for the same register names.
- Consumers are expected to use AMD GPU display register-access helpers that understand the `reg...` and `..._BASE_IDX` convention.
- The address block comments encode generated metadata such as `dce_dc_opp_abm1_dispdec` and base addresses, but the comments are not parsed by C compilation.
- The definitions rely on preprocessor global namespace uniqueness. The repeated instance patterns are disambiguated by instance suffixes such as `ABM1`, `OTG2`, `DP0`, and `DIG1`.

## Risks

- Generated-header drift is the primary risk. Hand-editing a single offset or base index can silently misprogram display hardware.
- The chunk boundaries split hardware blocks. `ABM0` is partial at the start, and `DIG2` is partial at the end; a report or validator that treats this chunk as a complete block would miss registers from adjacent chunks.
- Repeated instance blocks are highly regular but not interchangeable. Copy/paste or generator errors in one instance can be hard to detect by inspection because names and offsets differ only by instance and offset stride.
- Register names encode semantics, but field meanings are not present here. Correct use requires cross-reference to mask/shift headers and the AMD display code that sequences writes.
- Macros expose raw constants without type safety. Incorrect pairing of a `reg...` macro with an unrelated field mask can compile successfully.

## Unresolved Cross-Chunk References

- Lines before 7651 contain the start of the `ABM0` address block and earlier `ABM0` PWM/ACE/luma/histogram definitions. This chunk only sees `ABM0` histogram result 7 base index through result 24 and master lock.
- Lines after 10232 contain the rest of `DIG2`, including the paired base index for `regDIG2_HDMI_ACR_32_1` and later HDMI/AFMT/TMDS/DIG back-end definitions.
- Whole-file consumers need other chunks for DCCG, HUBP/DPP/MPC/DSC or other DCN 3.1.5 blocks that are not visible in this range.
- Field-level interpretation requires matching mask/shift generated headers for `dcn_3_1_5`, which are not included in this chunk.
