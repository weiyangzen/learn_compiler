# Chunk Research: chunk_48acff6953e0_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 42230-44689

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable C code. The visible range defines 2,136 `#define` entries: 1,070 `__SHIFT` macros and 1,066 `_MASK` macros. The shift/mask count is intentionally imbalanced in this slice because the requested range starts in the tail of one register group and ends before the final masks for another group.

The range begins inside the `DSCC0_DSCC_PPS_CONFIG20`/`DSCC0_DSCC_PPS_CONFIG21` display stream compression control area, then covers complete repeated DSCC/DSCCIF/DSC_TOP blocks for DSC instances 1-3, HPO top and stream-mapper fields, HPO HDMI stream encoder audio/video-packet blocks, HPO DP stream encoder/APG/DME/VPG blocks, and the beginning of DP symbol encoder 0 sideband-packet controls. The range ends inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`; the following `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_CONTROL` group starts after this chunk.

## APIs And Data Defined

The exported API is the generated register-field macro contract used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, generally as a 32-bit literal with an `L` suffix.

The visible address blocks and macro families are:

- `dce_dc_dsc0_dispdec_dsccif_dispdec`: `DSCCIF0_DSCCIF_CONFIG0` and `DSCCIF0_DSCCIF_CONFIG1` define DSC compressor input-interface underflow recovery/status/interrupt enable, input pixel format, bits per component, double-buffer update pending, and picture width/height fields.
- `dce_dc_dsc0_dispdec_dsc_top_dispdec`: `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL` define DSC clock enable, display/DSC clock root gate disables, debug enable, and test clock mux selection.
- `dce_dc_dsc1_dispdec_dscc_dispdec`, `dce_dc_dsc2_dispdec_dscc_dispdec`, and `dce_dc_dsc3_dispdec_dscc_dispdec`: repeated DSCC compressor register fields for instances 1, 2, and 3. These include compressor topology/configuration, rate-control model size, ICH disable, double-buffer status, detailed interrupt status/enable fields, PPS programming fields, memory-power controls, error counters, rate-buffer fullness fields, and rate-control-buffer fullness fields.
- `dce_dc_dsc1/2/3_dispdec_dsccif_dispdec`: repeated DSCCIF input-interface fields matching the DSC0 DSCCIF pattern for input format, bit depth, underflow recovery/status, update pending, and picture dimensions.
- `dce_dc_dsc1/2/3_dispdec_dsc_top_dispdec`: repeated DSC_TOP clock/debug fields. Instance 1 only exposes top control in this range; instances 2 and 3 include the same top control style visible here.
- `dce_dc_hpo_hpo_top_dispdec`: `HPO_TOP_CLOCK_CONTROL` and `HPO_TOP_HW_CONTROL` define HPO DP and HPO HDMI stream/backend/generic clocks, root clock gate disables, source clock gate disables, stream encoder clock enables, and HPO hub memory power-force/disables.
- `dce_dc_hpo_dp_stream_mapper_dispdec`: `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` expose HPO DP stream-to-link mapping select fields.
- `dce_dc_hpo_hdmi_stream_enc0_afmt_afmt_dispdec`: `AFMT5_*` fields define HDMI audio/AFMT controls: VBI and audio packet controls, audio infoframe words, IEC 60958 channel-status words, audio CRC control/result, ramp controls, status, infoframe control, audio source control, interrupt status, and AFMT memory power state.
- `dce_dc_hpo_hdmi_stream_enc0_dme_dme_dispdec`: `DME5_DME_CONTROL` and `DME5_DME_MEMORY_CONTROL` define HDMI display metadata engine enable/update/readback controls, AV mute controls, metadata line/reference fields, and memory power states.
- `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`: `VPG5_*` fields define generic-packet access/data, generic sideband packet frame-update/immediate-update controls for generic packet slots 0-14, generic status/conflict bits, VPG memory power, ISRC access/data, and MPEG infoframe fields.
- `dce_dc_hpo_dp_stream_enc0_dispdec`: `DP_STREAM_ENC0_*` fields define DP stream encoder clock control, input mux selection, audio enable, clock ramp adjuster FIFO status/control, and spare bits.
- `dce_dc_hpo_dp_stream_enc0_apg_apg_dispdec`: `APG0_*` fields define DP audio packet generator enable/reset/clock controls, packet controls, debug generation, CRC control/result, status, memory power, and spare bits.
- `dce_dc_hpo_dp_stream_enc0_dme_dme_dispdec`: `DME6_*` fields define the DP stream metadata engine equivalent of the HDMI DME5 fields.
- `dce_dc_hpo_dp_stream_enc0_vpg_vpg_dispdec`: `VPG6_*` fields define the DP stream generic packet generator equivalent of VPG5.
- `dce_dc_hpo_dp_sym32_enc0_dispdec`: `DP_SYM32_ENC0_*` fields define symbol encoder 0 control, video FIFO control, video MSA double-buffer controls, pixel format, MSA data words, hblank control, and generic sideband packet controls 0-14.

## Control Flow

There is no direct runtime control flow in this chunk. It is a compile-time namespace of bit positions and masks. The implied runtime flow is in consumer display-driver code:

1. DCN 3.2.1 code includes this shift/mask header with the matching DCN 3.2.1 register offset header.
2. Register list macros or register accessor tables bind offset, mask, and shift identifiers by name.
3. Runtime display code programs memory-mapped hardware registers through read/modify/write helpers, field setters/getters, polling helpers, and interrupt acknowledgement helpers.
4. These constants determine which bits are written, read, masked, shifted, or acknowledged in DSC, HPO HDMI, HPO DP, AFMT, DME, VPG, APG, and DP symbol encoder hardware.

For DSC/DSCC fields, the implied flow is display stream compression setup: configure slice count and rate-control PPS fields, enable/clock DSC blocks, wait for double-buffer update completion, monitor rate-buffer conditions, and collect error metrics. For HPO HDMI/DP fields, the implied flow is stream encoder bring-up: select stream mappings and input muxes, enable clocks, program audio metadata and generic sideband packets, trigger frame or immediate updates, poll pending bits, and manage memory power state. For APG/AFMT/DME/VPG fields, consumers use the constants to configure audio packets, infoframes, metadata packets, CRC/status reporting, and packet-generator update timing.

## State And Data Effects

The macros allocate no storage and change no state by themselves. State effects occur only when external driver code applies these constants to hardware registers.

The hardware state described by this chunk includes:

- DSC compressor configuration: ICH reset policy, number of slices per line, alternate ICH encoding, vertical slice count, rate-control model size, disable-ICH bit, and double-buffer update pending status.
- DSC PPS programming: bit depths, line-buffer depth, block prediction, bits-per-pixel integer/fractional fields, picture/slice dimensions, chunk size, initial transmit/decode delays, scale increment/decrement intervals, BPG offsets, initial/final offsets, flatness QP bounds, RC model size, RC edge factors, quantization increment limits, target offsets, RC buffer thresholds, and range min/max QP/BPG offset pairs.
- DSC status/error reporting: interrupt occurred and interrupt enable fields for rate-buffer overflow/underflow, rate-control model overflow, and end-of-frame-not-reached events; per-channel squared error lower/upper registers; max absolute error registers; rate-buffer and rate-control-buffer max fullness levels.
- DSC and packet memory power controls: force, disable, default low-power state, and readback power-state fields for DSCC, native 4:2:2 DSCC memory, AFMT, DME, VPG, APG, and HPO hub memories.
- HPO clock and stream mapping state: HPO DP/HDMI stream/backend/generic clock enables, root/source gate disables, stream encoder clock enables, and DP stream mapper link selection.
- HDMI AFMT state: audio packet enable/update, VBI packet handling, audio infoframe contents, IEC 60958 fields, CRC generation/continuous mode, ramp controls, audio FIFO validity, infoframe send/line controls, interrupt bits, and selected audio source.
- DME state: metadata engine enable/reset/update/read, AV mute, metadata line number, reference mode, DME version, and generic packet data memory power state.
- VPG state: generic packet access indexes, packet data bytes, frame-update and immediate-update bits/pending bits for slots 0-14, conflict/lock status, ISRC access/data, MPEG infoframe contents, and packet generator memory power state.
- DP stream encoder/APG/symbol encoder state: DP stream encoder clocks, source mux, audio enable, ramp FIFO status, APG audio generator packet/CRC/status fields, symbol encoder enable/reset, video FIFO thresholds, MSA double-buffer pending/update controls, video pixel format, MSA payload words, hblank timing, and sideband GSP transmission controls.

If any mask or shift is wrong, the header can still compile. The failure would surface as incorrect hardware programming: broken DSC PPS programming, missed DSC interrupts, bad compression quality/accounting, stuck double-buffer updates, incorrect HPO clock gating, missing HDMI/DP audio or metadata packets, stale generic packet updates, invalid stream-to-link mapping, or incorrect sideband packet timing.

## Dependencies

This chunk depends on generated header context outside the requested range:

- The include guard, generation metadata, and any header-level grouping macros are outside this slice.
- Register address offsets are not defined here; consumers need the matching `dcn_3_2_1_offset.h` file.
- The range relies on the ASIC register database or generator for field widths, access semantics, reset values, side effects, and repeated-instance consistency.
- Runtime users are in AMD display code that builds register tables and calls register helper macros/functions. This chunk provides only preprocessor constants, not those helpers.
- Similar macro families exist in adjacent DCN generation headers, but consumers must pair these masks/shifts with DCN 3.2.1 offsets and hardware. Cross-generation copy/paste can silently compile with the wrong bit layout.

No functions, structs, enums, inline helpers, storage objects, or linkable symbols are introduced in this range. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- Boundary risk: the first visible lines continue `DSCC0_DSCC_PPS_CONFIG20` from the previous chunk, and the last visible lines stop before all of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` and the following SDP-control registers are complete.
- The main invariant is mask/shift alignment. Each `_MASK` must describe the same field as its paired `__SHIFT`, and consumers rely on this by name without local validation.
- Repeated DSCC1/2/3, DSCCIF0/1/2/3, DSC_TOP0/1/2/3, VPG5/6, and DME5/6 blocks are mechanically similar. A generator drift in one instance could affect only one DSC or HPO stream path while all other paths work.
- Dense interrupt naming raises misuse risk. `*_OCCURRED`, `*_INT_EN`, status, and ack-like fields are adjacent in the same register families; using the wrong mask can miss, mask, or fail to clear an event.
- Double-buffer pending/update bits appear in DSC, DSCCIF, AFMT, VPG, and DP symbol encoder controls. Polling or update ordering bugs in consumers can leave stale packet/video metadata programmed even when the mask definitions are syntactically correct.
- Memory-power fields mix force, disable, default low-power state, and readback state bits. Wrong bit positions can cause display power regressions, blocked clock gating, or unexpected light-sleep behavior.
- Full-width data/status masks such as `0xFFFFFFFFL` and high-bit masks require consumers to preserve intended unsigned width behavior and avoid signed-shift assumptions.
- Generated macro names are the ABI between this header and register-list code. Renaming or deduplicating these constants manually would break consumers even if the numeric values remain unchanged.

## Unresolved Cross-Chunk References

- Lines before 42230 contain the start of `DSCC0_DSCC_PPS_CONFIG20` and earlier DSCC0 PPS/configuration fields. This chunk only sees the tail of DSCC0 range programming plus later DSCC0 status/memory/error/fullness fields.
- Lines after 44689 finish `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` and continue into additional DP symbol encoder SDP-control/status definitions.
- The matching register-offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`, is required to bind these fields to MMIO addresses.
- Runtime users in DSC setup, HPO DP/HDMI stream encoder setup, AFMT/audio, DME metadata, VPG generic-packet, APG audio, interrupt, and power-management code are outside this chunk.
- The source hardware register database that generated these field names and values is not visible here, so reset values, access type, write-one-to-clear behavior, and side effects cannot be proven from this slice alone.
