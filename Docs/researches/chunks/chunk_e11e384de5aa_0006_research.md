# Chunk Research: chunk_e11e384de5aa_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`  
Line range: 13063-13875

## Scope

This chunk is the final portion of the generated DCN 2.1.0 register offset header. It contains preprocessor constants for Azalia F0 audio endpoint indexed register blocks, then closes the file include guard. There are no C functions, structs, or executable routines here; the visible API is a set of `#define` names mapping hardware register symbolic names to small numeric offsets.

The requested range begins in the middle of the `azf0endpoint0_endpointind` block and then covers complete output endpoint blocks `azf0endpoint1_endpointind` through `azf0endpoint7_endpointind`. It also covers complete input endpoint blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`.

## APIs And Register Contracts

- Output endpoint macros use the form `ixAZF0ENDPOINT<n>_AZALIA_F0_*` for endpoint numbers 0 through 7. Each block has `// base address: 0x0`, so the macro value is the per-block indexed register offset rather than a full MMIO address.
- The output endpoint blocks expose codec converter offsets for audio widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats and rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max. These occupy offsets such as `0x0001` through `0x0009` and `0x000c` through `0x000e`.
- Output endpoint pin-control offsets include audio widget and pin capabilities, unsolicited response control, pin sense, widget control, channel speaker, audio descriptors 0 through 13, multichannel enable state, lipsync response, HBR response, sink info 0 through 8, hot-plug control, configuration defaults, multichannel mode, codec channel-status override registers 0 through 8, association info, digital output status, LPIB snapshot/timer registers, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- The visible output endpoint blocks are intentionally repetitive. Endpoint 1 through endpoint 7 repeat the same offset map as the visible endpoint 0 tail: for example `...CHANNEL_STREAM_ID` is `0x0003`, `...AUDIO_DESCRIPTOR0` is `0x0028`, `...HOT_PLUG_CONTROL` is `0x0054`, and `...AUDIO_FORMAT_CHANGED_INT_STATUS` is `0x006e` for every endpoint.
- Input endpoint macros use the form `ixAZF0INPUTENDPOINT<n>_AZALIA_F0_CODEC_INPUT_*` for input endpoint numbers 0 through 7. Each block also has `// base address: 0x0`.
- Input endpoint converter offsets are a smaller set: audio widget capabilities at `0x0001`, converter format at `0x0002`, channel/stream ID at `0x0003`, digital converter at `0x0004`, stream formats at `0x0005`, and supported size/rates at `0x0006`.
- Input endpoint pin-control offsets include input pin audio widget capabilities, input pin capabilities, unsolicited response, input pin sense, widget control, multichannel enable, multichannel enable2, HBR response, channel allocation, hot-plug control, unsolicited response force, configuration default, LPIB snapshot/timer registers, input status control, and infoframe. These repeat for endpoints 0 through 7 with values from `0x0020` through `0x0068`, with gaps where the input map has no output-only audio descriptor, sink-info, codec override, or audio interrupt-status registers.
- The final `#endif` closes `_dcn_2_1_0_OFFSET_HEADER`, making this chunk responsible for the end of the header's public include contract.

## Control Flow

There is no runtime control flow. The only compile-time behavior in this chunk is macro substitution and the final include-guard close. Consumers include this header and use the `ix...` constants when programming or querying DCN 2.1 Azalia audio endpoint registers through the AMD display register-access helpers.

The address-block comments provide grouping metadata for generated code readers, but they do not affect preprocessing or compilation.

## State And Invariants

- The chunk defines immutable preprocessor constants only. It introduces no storage, no initialization order, and no mutable state.
- Output endpoint 1 through 7 blocks share an invariant register layout: the same suffix maps to the same offset for every endpoint index. The visible tail of endpoint 0 follows the same pattern, but the first two endpoint 0 converter macros are outside this chunk.
- Input endpoint 0 through 7 blocks share an invariant register layout: each input endpoint suffix maps to the same offset for every endpoint index.
- All address blocks in this range report base address `0x0`. Correct access therefore depends on the caller selecting the correct indexed register block or endpoint context outside this header; the macro value alone is not globally unique.
- Macro names encode direction and endpoint number. Output endpoints use `ENDPOINT<n>` and include output-specific pin/audio status registers; input endpoints use `INPUTENDPOINT<n>` and include input-specific channel allocation, input status control, and infoframe offsets.

## Dependencies

- The header guard and license/header material are defined before this chunk. This range relies on the earlier `#ifndef _dcn_2_1_0_OFFSET_HEADER` / `#define _dcn_2_1_0_OFFSET_HEADER` pair and closes it at line 13875.
- This file is included by DCN 2.1 AMD display code, including `dmub_dcn21.c`, DCN21 IRQ service, GPIO factory/translator, and DCN21 resource setup. Those users provide the actual register read/write helpers and decide which symbolic offsets are used.
- Bit-field masks and shifts are not in this offset header. Consumers that need field-level access depend on the companion `dcn_2_1_0_sh_mask.h` or other generated register metadata.
- The `ix` prefix suggests indexed-register constants rather than direct `mm` register addresses. Correct interpretation depends on AMD display infrastructure that knows how to route endpoint indexed accesses.
- Hardware meaning comes from the DCN 2.1 Azalia/HD-audio display block specification. This chunk only names offsets; it does not define reset values, bit layouts, access widths, side effects, or read/write permissions.

## Risks And Edge Cases

- The requested range starts at line 13063, inside `azf0endpoint0_endpointind`. A per-file summary must recover the missing endpoint 0 block header and the missing `PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CONTROL_CONVERTER_FORMAT` lines from the previous chunk.
- Because each endpoint block repeats many nearly identical names and values, manual edits are high risk. A one-digit endpoint-number typo can compile successfully while addressing the wrong endpoint.
- The repeated `base address: 0x0` can be misleading if treated as an absolute address. These constants need the proper indexed register address space selected by caller code.
- Output and input endpoint layouts are similar but not interchangeable. Output endpoints include audio descriptors, sink info, channel-status override, wireless display, remote keepalive, and audio interrupt status; input endpoints instead expose channel allocation, input status control, and infoframe. Code generation or refactoring that assumes one common table would risk invalid register accesses.
- The chunk ends the include guard. Adding generated content after line 13875 would place it outside the guard unless the guard structure is changed.
- No local validation checks detect duplicate values, missing offsets, or mismatched generated names. Correctness depends on the register generator and hardware source data.

## Unresolved Cross-Chunk References

- The beginning of `azf0endpoint0_endpointind` is in the previous chunk, including its address-block comment and first two converter offset macros.
- Earlier chunks define the rest of `dcn_2_1_0_offset.h`, including direct `mm...` register offsets, base-index macros, stream blocks immediately before this endpoint section, and the include-guard opening.
- Field masks and shifts for these registers are outside this chunk, likely in `dcn_2_1_0_sh_mask.h`; this range cannot describe bit-level APIs.
- The call sites that use these endpoint offsets are outside this header. This chunk alone does not show whether every endpoint macro is referenced by DCN21 runtime code or whether some are generated but currently unused.
