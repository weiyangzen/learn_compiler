# Chunk Research: chunk_1934f58b95b7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 27737-30157

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register shift/mask header. It contains C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD display code to update MMIO registers.

The range is data-only. It contains no functions, structs, enums, inline helpers, or executable statements. The visible content starts in the middle of `HPD0_DC_HPD_FAST_TRAIN_CNTL` masks, covers HPD1-HPD4 hotplug-detect field definitions, then covers a full DP0 stream/link field block, a full DIG0 front-end/HDMI/TMDS field block, and the beginning of DP1 through the `DP1_DP_GSP8_CNTL` shift fields. It ends before the corresponding `DP1_DP_GSP8_CNTL` masks.

Within the requested line range there are 2,169 `#define` lines: 1,087 shift constants, 1,082 mask constants, and 232 distinct register-prefix groups. The mismatch between shift and mask counts is expected for this chunk because both the start and end boundaries split register groups.

## APIs And Data Defined

- The exported API is a set of generated macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Field shift constants define the bit position used by register helper macros to encode and decode fields, for example HPD interrupt bits, DP secondary packet controls, HDMI generic packet controls, TMDS control symbols, and DisplayPort metadata scheduling bits.
- Field mask constants define the bit coverage inside each 32-bit register word. Examples visible in this range include single-bit control/status masks, small packed enable fields, byte-sized timer fields, 16-bit line-number fields, and full upper-half timing/line fields such as `0xFFFF0000L`.
- The HPD blocks expose repeated field layouts for `HPD1_DC_HPD_INT_STATUS`, `HPD*_DC_HPD_INT_CONTROL`, `HPD*_DC_HPD_CONTROL`, `HPD*_DC_HPD_FAST_TRAIN_CNTL`, and `HPD*_DC_HPD_TOGGLE_FILT_CNTL`. These fields cover hotplug sense, delayed sense, RX interrupt status, interrupt acknowledge/polarity/enable, HPD enable, connection/RX timers, fast-training delays, and toggle-filter connect/disconnect delays.
- The DP0 block exposes field definitions for link control, pixel format, MSA colorimetry and timing, stream control, steer FIFO, DPHY training/symbol/8b10b/PRBS/scrambler/CRC controls, secondary-data packet controls, audio M/N, MST MSE slot allocation tables and status, MSO, DSC mode, double-buffer controls, metadata transmission, ALPM, GSP8-GSP11 controls, GSP double-buffer status, and auxless ALPM controls.
- The DIG0 block exposes fields for digital front-end control, output CRC, test/random patterns, FIFO controls, HDMI metadata and control/status packets, HDMI audio/ACR/VBI/infoframe/generic packet scheduling, guard-band control, ACR values and status, AFMT control, digital back-end enable, TMDS control symbols, TMDS DC balancer, generated control symbols, DIG version, and forced disable.
- The DP1 block repeats the DP0-style DisplayPort stream/link schema through `DP1_DP_GSP8_CNTL` shift definitions. The chunk includes the complete DP1 definitions through `DP1_DP_ALPM_CNTL` and only the first half of `DP1_DP_GSP8_CNTL`.

## Control Flow

There is no direct runtime control flow in this header slice. The constants affect control flow indirectly through register access helpers:

1. `dcn321_resource.c` includes this header and the matching DCN 3.2.1 offset header.
2. Resource and hardware-object macros paste register and field names into these generated macro names.
3. Register helper calls such as `REG_UPDATE`, `REG_SET`, `REG_GET`, and related field-table initialization macros use the shifts and masks to encode writes or decode reads.
4. The resulting MMIO operations drive hotplug detection, DisplayPort stream setup, HDMI packet scheduling, metadata packet transmission, link training/status handling, and low-power link control.

Because the data is compiled into register tables, an incorrect shift or mask can change later driver behavior without changing any visible C branch in this file.

## State And Data Effects

- This chunk does not allocate memory, mutate software state, or perform MMIO by itself.
- Its constants describe mutable hardware state in DCN DIO blocks. Consumers can write HPD interrupt enables and acknowledgements, HPD timers and filters, DP stream/link controls, packet scheduling enables, line-number triggers, DPHY training/debug controls, HDMI infoframe and generic packet controls, and double-buffering controls.
- Consumers can also read hardware state fields such as HPD sense/status, DP send-pending/send-active/deadline-missed flags, CRC results, MSE SAT status, ACR status, and double-buffer taken/pending bits.
- The repeated DP0/DP1 and HPD instance naming is part of the state model: token-pasting code selects a hardware instance by prefix, while the field suffix supplies common bit semantics.
- Partial chunk boundaries matter for state interpretation. The HPD0 fast-training register lacks its visible shift definitions in this chunk, and `DP1_DP_GSP8_CNTL` lacks its visible mask definitions here.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` directly includes `dcn_3_2_1_sh_mask.h` and `dcn_3_2_1_offset.h` to build DCN 3.2.1 register tables.
- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`; this chunk provides fields, not register addresses.
- Stream encoder register tables in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` reference many visible DP/DIG registers through `SRI_ARR(...)`, including HDMI generic packet controls, DP MSA timing, DP secondary-packet controls, DP metadata transmission, and DP GSP controls.
- Field tables in `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.h` consume visible fields through `SE_SF(...)`, including HDMI generic packet fields, DP metadata packet fields, DP DSC mode, DP double-buffer disable, MSA timing/colorimetry fields, and GSP packet fields.
- HPD-related fields are used by interrupt and link-encoder paths, including generic HPD acknowledge logic in `sources/linux/drivers/gpu/drm/amd/display/dc/irq/irq_service.c` and DCN DIO link-encoder construction paths that depend on HPD control/status semantics.
- Register access depends on AMD display helper infrastructure from `reg_helper.h`, including token-pasting macros that require exact generated names.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can make later MMIO writes touch the wrong hardware field.
- Macro names are ABI-like inside the driver. Token-pasting consumers require the register prefix, field name, and `__SHIFT`/`_MASK` suffixes to match exactly.
- Shift and mask constants must remain paired for a given field. This chunk is not self-contained, so local validation must allow the split `HPD0_DC_HPD_FAST_TRAIN_CNTL` and `DP1_DP_GSP8_CNTL` groups.
- Repeated instance blocks must stay aligned. HPD1-HPD4 share a schema, and DP1 mirrors DP0 for most fields; a copy error between instances would compile but program a different link or hotplug block incorrectly.
- Several fields are status/acknowledge or pending/taken bits. Confusing a status mask with a write-one-to-clear or enable mask in consumers can lose interrupts, leave pending packet sends stuck, or misreport link state.
- Packet scheduling fields include line-number and send-any-line controls for HDMI and DP secondary data packets. Wrong masks can place HDR/metadata/infoframe packets on unintended lines or suppress them.
- DP secondary packet GSP controls have many repeated narrow fields (`SEND`, `PENDING`, `DEADLINE_MISSED`, `SEND_ANY_LINE`, line numbers, DB disables). These are high-risk for mechanical generation mistakes because the names differ mainly by packet number.
- Some masks intentionally cover packed multi-lane or multi-stream fields, such as MSO metadata enables and MSO/GSP enable nibbles. A checker must not assume every non-single-bit mask is suspicious.

## Unresolved Cross-Chunk References

- Lines before 27737 contain the start of the HPD0 block, including `HPD0_DC_HPD_FAST_TRAIN_CNTL` shift definitions and earlier HPD0 status/control fields.
- Lines after 30157 contain the rest of `DP1_DP_GSP8_CNTL`, including the mask constants, followed by later DP1 GSP controls, additional DP/DIG instances, and the closing portions of the generated header.
- Register offsets and base indices are outside this file and must be resolved through the matching DCN 3.2.1 offset header.
- The generated source database for these masks and shifts is not visible, so the authoritative reason for field widths, reserved gaps, and instance differences remains external.
- Actual behavior depends on consuming code in DCN 3.2/3.2.1 DIO stream encoder, link encoder, IRQ, and resource construction files; this chunk only provides the bitfield constants they consume.
