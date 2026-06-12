# Chunk Research: chunk_f0b4eb090e7f_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 32557-34953

## Scope

This chunk is a generated DCN 3.2.0 register shift/mask header slice for DIO DisplayPort and digital encoder blocks. It starts at the mask half of `DP3_DP_VID_MSA_VBID`, covers the remainder of the visible `DP3` DisplayPort register field definitions, covers a full `DIG3` digital encoder/HDMI/TMDS field block, covers the start through most of the `DP4` DisplayPort field block, then enters the `DIG4` display encoder block and stops mid-`DIG4_HDMI_CONTROL`.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API is 2,173 `#define` constants: 1,087 `__SHIFT` macros and 1,086 `_MASK` macros. The shift count is higher because this chunk ends after several `DIG4_HDMI_CONTROL` shift definitions and only the first seven matching masks; the remaining three masks continue after line 34953.

## APIs And Data Defined

- The public surface is the generated macro naming contract `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` constant gives a hardware bitfield start position. Each `_MASK` constant gives the corresponding field mask, almost always for a 32-bit MMIO register value and with the `L` suffix.
- These definitions are meant to be consumed with the matching DCN 3.2.0 register offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`. The offset header locates registers; this header packs and unpacks fields in those registers.

Major visible register groups:

- `DP3_*` continuation: video stream-disable interrupt fields, DPHY controls, training pattern/symbol/8b10b/PRBS/scrambler/CRC/MST-CRC/fast-training fields, secondary-data-packet controls, audio N/M and timestamp fields, multi-stream encoder rate/SAT/status fields, main stream attribute timing fields, MSO and DSC controls, data buffer controls, MSA/VBID miscellaneous fields, metadata transmission, ALPM, GSP8-GSP11 controls, GSP enable double-buffer status, and AUX-less ALPM timing/interrupt controls.
- `DIG3_*`: front-end source/stereosync/bypass/Dolby/TMDS selection; output CRC; clock, static, and random test patterns; FIFO reset/calibration/error fields; HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls; HDMI GC and DB controls; ACR values and status; AFMT; DIG back-end enable/state fields; TMDS control-character, feedback, stereosync, sync pattern, control-bit, DC-balancer, and control-generation fields; DIG version and force-disable bits.
- `DP4_*`: starts at `DP4_DP_LINK_CNTL` and repeats the DisplayPort link/video/MSA/DPHY/secondary-data/MSE/MSO/DSC/DB/ALPM/GSP/AUX-less ALPM layout seen for `DP3`, with the `DP4` instance prefix. Unlike `DP3`, this chunk includes the beginning of the instance, including link enable, stream clock enable, pixel encoding, colorimetry, video stream control, steering FIFO, timing, video N/M, link framing, HBR2 eye pattern, and MSA/VBID definitions.
- `DIG4_*` beginning: front-end control, output CRC, clock/test/random pattern, FIFO control, HDMI metadata packet control, and the first visible portion of HDMI control.

The `DP3` and `DP4` blocks are intentionally regular instance-specific copies. The same field names generally recur with only the `DP3_` or `DP4_` register prefix changed, which lets AMD display code build per-link register tables using token-pasted names.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior is affected indirectly when DCN 3.2 display code includes this header and uses register helper macros to construct MMIO reads, writes, and read-modify-write operations.

The typical consuming flow is:

1. DCN 3.2 code includes the DCN 3.2.0 offset and shift/mask headers.
2. Register-list macros bind symbolic register names to offsets and field names to the matching `__SHIFT` and `_MASK` macros.
3. Register helper code clears a field mask, shifts a new value by the field shift, then writes the composed value to hardware, or reads a register and extracts a field with the same constants.
4. Hardware-side behavior changes in the DisplayPort link, DPHY, secondary-data-packet, HDMI/TMDS, FIFO, ALPM, and digital front/back-end blocks.

Several visible fields are status, interrupt, pending, acknowledge, or clear style by name. These fields feed consumer-side polling and interrupt handling, such as video stream disable interrupts, DPHY fast-training completion, CRC result validity, GSP send pending/deadline-missed states, GSP enable double-buffer pending state, ALPM wakeup interrupt state, FIFO reset/error status, HDMI packet errors, and metadata packet missed flags.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants are compile-time data used to encode values written to DCN display MMIO registers and decode values read back from those registers.
- Consumer writes using these masks can enable or disable DisplayPort streams, FEC, scramblers, PRBS/test patterns, secondary-data packet streams, audio packet generation, MST/MSE slot allocation, DSC/MSO modes, metadata/GSP packet scheduling, ALPM transitions, FIFO reset/calibration, HDMI scrambling/deep-color behavior, and TMDS pattern/control generation.
- Consumer reads using these masks observe link and encoder state such as FEC active/ready, CRC result validity/results, MST CRC phase status, fast-training state/completion, secondary packet pending/deadline state, MSE SAT status, GSP double-buffer pending, ALPM wakeup status, FIFO reset/error/calibration, HDMI error status, ACR status, and DIG version.
- Fields with names ending or containing `ACK`, `CLEAR`, `RESET`, `SEND`, `FORCE`, `PENDING`, `MISSED`, `MASK`, `STATUS`, and `INT` are side-effect sensitive in typical hardware register contracts. This header exposes bit positions only; access direction, reset values, and write-one-to-clear behavior must be known by consumers from hardware documentation or driver conventions.

## Dependencies

- Direct consumers of `dcn_3_2_0_sh_mask.h` visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
- The matching register address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- The macros depend on AMD DC register helper conventions that paste register names and field names into `*_MASK` and `*__SHIFT` identifiers.
- Closely related generated headers for neighboring DCN ASIC revisions and instances provide similar layouts, but these constants are the DCN 3.2.0-specific ABI for this driver code.

## Risks And Invariants

- Generated-map fidelity is the main invariant. A one-bit shift or mask error can silently program the wrong hardware field while still compiling.
- Macro spelling is part of the API. Token-pasting consumers require exact register prefixes, double-underscore separators, and suffixes.
- The range starts and ends mid-register. `DP3_DP_VID_MSA_VBID` shifts are before this chunk, while the final `DIG4_HDMI_CONTROL` masks for `HDMI_UNSCRAMBLED_CONTROL_LINE_NUM`, `HDMI_DEEP_COLOR_ENABLE`, and `HDMI_DEEP_COLOR_DEPTH` are after this chunk.
- Repeated `DP3`/`DP4` and `DIG3`/`DIG4` layouts must remain instance-consistent. A copied macro with the wrong instance prefix can compile but target the wrong physical link or encoder.
- Several registers pack multiple interrupt/status/ack/mask bits into one word. Off-by-one or off-by-field mistakes can acknowledge or mask the wrong event, especially in `DP*_VID_INTERRUPT_CNTL`, `DP*_DP_DPHY_FAST_TRAINING_STATUS`, `DP*_DP_GSP_EN_DB_STATUS`, `DP*_DP_AUXLESS_ALPM_CNTL5`, and HDMI error controls.
- Secondary data and GSP controls contain send, pending, deadline-missed, priority, and line-reference fields. Consumer code must preserve unrelated packet-slot fields during read-modify-write updates.
- FIFO, DPHY, PRBS, scrambler, test-pattern, and TMDS controls can intentionally disrupt active display output when programmed incorrectly.
- `_MASK_MASK` names such as `DP_VID_STREAM_DISABLE_MASK_MASK` and `HDMI_ERROR_MASK_MASK` are not typos in this generated style; the first `MASK` is part of the hardware field name and the second is the macro suffix.

## Unresolved Cross-Chunk References

- Lines before 32557 contain the beginning of the `DP3` instance, including complete definitions for earlier DP3 link/video/MSA registers and the `DP3_DP_VID_MSA_VBID` shift definitions paired with the first two masks in this chunk.
- Lines after 34953 contain the remaining masks for `DIG4_HDMI_CONTROL` and the rest of the `DIG4` HDMI/TMDS/back-end register block.
- Absolute register addresses, per-instance base addresses, and register-list aggregation are outside this chunk and must be resolved through `dcn_3_2_0_offset.h` and DCN 3.2 display code.
- Legal field values, reset defaults, read/write permissions, and write-one-to-clear behavior are not defined here. They must come from AMD hardware documentation or from consuming driver code.
- This generated header does not independently explain feature-level policy, such as when DCN 3.2 code chooses DP versus HDMI programming, ALPM timing, MST slot allocation, DSC/MSO enablement, or metadata/GSP packet scheduling.
