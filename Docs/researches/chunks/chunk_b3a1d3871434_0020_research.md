# Chunk Research: chunk_b3a1d3871434_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 47322-49716

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 register shift/mask header. It contains 2,137 preprocessor `#define` constants: 1,063 `__SHIFT` macros and 1,074 `_MASK` macros. There are no C functions, structs, enums, declarations, or executable statements in this range.

The range starts inside `VPG6_VPG_GSP_FRAME_UPDATE_CTRL`, after the first frame-update shift fields for generic packets 0-12. It then covers the end of the VPG6 block, complete HPO DP stream/audio/metadata/VPG/symbol-encoder field blocks for stream instances 2 and much of 3, and a complete `DP_SYM32_ENC1` and `DP_SYM32_ENC2` symbol-encoder field set. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`; its last two masks and later GSP controls are outside this chunk.

## APIs And Data Defined

- The public API surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define a bitfield's least-significant bit. `_MASK` constants define the already-positioned mask consumed by AMD display register helpers.
- This file provides field positions and masks only. It must be paired with the matching offset header `dcn_4_1_0_offset.h` to form complete MMIO register access metadata.
- Visible address blocks include `dcn_dcec_hpo_dp_stream_enc1_vpg_vpg_dispdec`, `dcn_dcec_hpo_dp_sym32_enc1_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_apg_apg_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_dme_dme_dispdec`, `dcn_dcec_hpo_dp_stream_enc2_vpg_vpg_dispdec`, `dcn_dcec_hpo_dp_sym32_enc2_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_apg_apg_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_dme_dme_dispdec`, `dcn_dcec_hpo_dp_stream_enc3_vpg_vpg_dispdec`, and the beginning of `dcn_dcec_hpo_dp_sym32_enc3_dispdec`.

Major visible register families:

- `VPG6`, `VPG7`, and `VPG8` define generic packet access/data byte fields, GSP frame-update and immediate-update bits for generic packets 0-14, pending bits, generic lock/conflict status, VPG memory-power control, ISRC 1/2 indexed data fields, and MPEG info packet byte/update fields.
- `DP_STREAM_ENC2` and `DP_STREAM_ENC3` define stream encoder clock enable/status/gating fields, input mux selection, audio stream enable, clock-ramp adjuster FIFO controls/status, and spare register fields.
- `APG2` and `APG3` define audio packet generator reset/enable and debug controls, packet source selection, ACP/audio info bytes, IEC 60958 debug fields, audio CRC control/result fields, debug ramp controls, audio/HBR/FIFO status, DTO debug counters, memory power, and spare fields.
- `DME7` and `DME8` define metadata engine control fields: HUBP requestor ID, enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission flags, and DME memory-power controls.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2` provide complete visible HPO DP 32-symbol encoder field sets: encoder enable/reset/status, pixel-to-symbol FIFO control/status, MSA and pixel-format double buffering, pixel encoding/component depth, MSA payload words 0-8, HBLANK minimum symbol width, GSP SDP controls 0-14, SDP/audio/metadata controls, framing and ATP controls, idle pattern selection, MSA/VBID/stream/panel replay controls, video CRC, symbol count, ALPM sleep/wake/ready/status/interrupt controls, memory power, and spare fields.
- `DP_SYM32_ENC3` begins the same symbol-encoder pattern through MSA fields, HBLANK, and GSP SDP controls 0-4, but is incomplete at this chunk boundary.

## Control Flow

There is no runtime control flow in the header itself. The constants affect control flow indirectly through generated register tables and MMIO helper paths:

1. DCN 4.1.0 display code includes `dcn_4_1_0_offset.h` and `dcn_4_1_0_sh_mask.h`.
2. Resource code builds register, shift, and mask tables with token-pasting macros such as `DCN31_VPG_MASK_SH_LIST(__SHIFT)`, `DCN31_APG_MASK_SH_LIST(_MASK)`, and `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST(...)`.
3. Runtime objects for stream encoders, VPGs, APGs, DMEs, and HPO DP symbol encoders select the instance-specific register table.
4. AMD display helpers then use the offset, shift, and mask metadata to compose writes, preserve unrelated register bits, and extract status fields.

Any wrong field value here therefore changes behavior only when consumer code reads, writes, or updates the corresponding hardware register.

## State And Data Effects

- The chunk itself has no mutable program state and performs no hardware access.
- Consuming code uses these constants to program HPO DisplayPort stream state, audio packet generation, metadata transmission, VPG generic sideband packets, symbol encoder video framing, CRC collection, panel replay controls, ALPM link-power behavior, and memory low-power states.
- Many fields represent hardware state or pending status rather than simple configuration: reset-done bits, FIFO overflow/underflow status, double-buffer pending/taken flags, trigger transmission pending/deadline-missed flags, audio CRC result bits, generic packet conflict status, ALPM wake interrupts, and memory power state.
- Several fields are clear-style controls in the same registers as status fields, including VPG conflict clear, APG FIFO overflow clear, DME metadata double-buffer/missed-transmission clear bits, CRC clear controls, and ALPM interrupt clear. Register-update callers must preserve unrelated fields and respect write-one or hardware-clear behavior.
- Repeated instance blocks are intended to be structurally similar. Correctness depends on `VPG6/7/8`, `APG2/3`, `DME7/8`, `DP_STREAM_ENC2/3`, and `DP_SYM32_ENC1/2/3` being bound to the matching hardware instances by resource construction.

## Dependencies

- Direct includers visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk cannot provide register addresses by itself.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` assembles relevant mask/shift tables using existing VPG, APG, and HPO DP stream encoder mask-list macros.
- The common consumer APIs are the AMD display register helper macro families, including `REG_GET`, `REG_SET`, `REG_UPDATE`, multi-field update helpers, and register-table constructors that paste register and field names into generated macro names.
- Field semantics depend on DC display modules outside this chunk, especially VPG/APG/DME handling, HPO DP stream encoder setup, metadata packet handling, audio packet generation, CRC paths, panel replay, and ALPM code.
- The authoritative generator input or ASIC register database is not visible here; this header is a generated hardware ABI contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit error in a shift or mask can compile cleanly while causing later MMIO updates to touch the wrong hardware field.
- Shift/mask pairs must remain aligned by exact register and field spelling. Token-pasting consumers rely on names like `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL10__GSP_PAYLOAD_SIZE_MASK` existing exactly.
- The chunk starts and ends inside field groups. Local pair-count or completeness checks will report false mismatches for `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` and `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4` unless adjacent chunks are considered.
- Repeated instance families are high risk for generation drift. A value copied from `DP_SYM32_ENC1` to `DP_SYM32_ENC2` may look plausible, but the prefix and table binding still determine the targeted hardware instance.
- Wide masks such as `0xFFFFFFFFL`, byte-lane masks, and repeated GSP control masks are intentional field layouts, not necessarily suspicious duplicates.
- Status, pending, and clear bits share several registers. Incorrect masks can leave pending state uncleared, accidentally clear status, or update configuration while a double buffer is pending.
- Several names encode hardware spelling as generated, including `VPG_GENERIC_CONFLICT_OCCURED`; consumers may rely on that exact misspelling.
- Manual edits are risky because this file has no type checking or local semantic validation beyond preprocessor macro expansion.

## Unresolved Cross-Chunk References

- Lines before 47322 contain the beginning of the `VPG6_VPG_GSP_FRAME_UPDATE_CTRL` field list, plus earlier stream-encoder/APG/DME/VPG content for preceding instances.
- Lines after 49716 contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL4`, GSP controls 5-14, and the rest of the instance-3 symbol-encoder field groups.
- This chunk cannot verify that every field macro has a matching register offset macro in `dcn_4_1_0_offset.h`; that requires cross-file generated-header analysis.
- Legal field encodings, reset values, access modes, and write-one-clear behavior are not represented in the macro names and require the ASIC register specification or the generator inputs.
- Runtime call paths that decide when to program these fields are outside the chunk, mainly in DCN401 resource construction, HPO DP stream encoder, VPG, APG, DME, audio, metadata, CRC, panel replay, and ALPM implementation code.
