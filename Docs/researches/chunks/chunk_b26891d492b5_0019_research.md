# Chunk Research: chunk_b26891d492b5_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 39881-42098

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 register shift/mask header. It contains 2,218 preprocessor `#define` constants: 1,108 `__SHIFT` macros and 1,110 `_MASK` macros. There are no C declarations, functions, structs, enums, or executable statements in this range.

The range starts inside the `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL` field definitions, with only the final two clock-control masks visible here. It then covers the rest of stream-encoder/audio/metadata/HPO DP register-field groups for instances 1 and 2, plus the beginning of instance 3. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`; the next chunk continues with `GSP_CONTROL8` and later fields.

## APIs And Data Defined

- The public surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the least-significant bit position of a field; `_MASK` constants define the already-positioned bit mask used by AMD display register helpers.
- The chunk is field metadata for register blocks, not register offsets. It must be paired with `dcn_3_5_1_offset.h` and register-table macros that name the same registers.
- Visible high-level block families are `DP_STREAM_ENC1/2/3`, `APG1/2/3`, `DME6/7/8`, `VPG6/7/8`, `DP_SYM32_ENC1/2/3`, `DP_LINK_ENC1`, and `DP_DPHY_SYM321`.
- The `DP_STREAM_ENC*` families define fields for clock enable/status bits, pixel and audio input mux selection, clock-ramp FIFO controls/status, and spare registers.
- The `APG*` families define audio packet-generator reset/enable, debug audio generation, packet source selection, audio CRC control/result, audio/HBR/FIFO status, memory-power state, and spare fields.
- The `DME*` families define metadata-engine control state, including HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission flags, and DME memory-power controls.
- The `VPG*` families define generic packet data access, GSP frame-update and immediate-update bits for generic packets 0-14 and their pending bits, generic status, memory power, ISRC data access, and MPEG info packet byte fields.
- The `DP_SYM32_ENC*` families define HPO DP 32-symbol encoder control, video FIFO, MSA double-buffer and payload registers, pixel format, HBLANK control, GSP sideband packet controls 0-14 for instances 1 and 2, SDP/audio/metadata control, VBID/stream/panel replay, video CRC, memory power, and spare fields. Instance 3 is only partially visible in this chunk.
- `DP_DPHY_SYM321` defines DPHY/SYM32 control and status, SAT update and virtual-channel rate controls, test-pattern controls and custom patterns, PRBS seeds, error status, symbol override, and CRC config/status/count fields.

## Control Flow

There is no runtime control flow in the chunk. The constants influence control flow indirectly through register-update helpers and register-table initialization:

1. DCN 3.5.1 code includes this header together with `dcn_3_5_1_offset.h`.
2. Resource code builds register, shift, and mask tables with token-pasting macros such as `SRI(...)`, `VPG_DCN31_REG_LIST_RI(...)`, `DCN31_VPG_MASK_SH_LIST(__SHIFT)`, `DCN31_VPG_MASK_SH_LIST(_MASK)`, `APG_DCN31_REG_LIST_RI(...)`, `DCN31_APG_MASK_SH_LIST(...)`, and `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST(...)`.
3. Runtime code selects the appropriate register-table instance for a stream encoder, VPG, APG, DME, link encoder, or DPHY block.
4. MMIO helpers use each shift/mask pair to compose or extract field values while programming display, audio, metadata, CRC, packet, and test-pattern hardware.

The visible field groups therefore affect behavior only when consumers read, write, or update the corresponding hardware registers.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- Consuming code uses these constants to mutate hardware state in HPO DP stream encoders, DisplayPort packet generators, audio packet generators, metadata engines, symbol encoders, link encoders, and DPHY/SYM32 blocks.
- Fields in this chunk control or report state for clocks, resets, FIFO levels/errors, audio stream routing, metadata double buffering, generic packet updates, infoframe bytes, CRC generation/results, virtual-channel scheduling, test-pattern generation, video stream enablement, VBID bits, panel replay controls, and low-power memory states.
- Many field sets are instance-repeated. The same field names recur across `APG1/2/3`, `VPG6/7/8`, `DME6/7/8`, and `DP_SYM32_ENC1/2/3`; correctness depends on the register-table consumer binding the intended instance to the intended hardware block.
- Status and clear fields share registers in several blocks, for example APG audio FIFO overflow status/clear, DME metadata taken/missed clear bits, and GSP transmission pending/deadline flags. Consumers must preserve unrelated bits when updating write-one or clear-style fields.

## Dependencies

- Direct includers visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk supplies field positions and masks, not MMIO addresses.
- DCN resource construction depends on local macro families in `dcn351_resource.c` to turn generated register names into tables for VPG, APG, and HPO DP stream-encoder objects.
- Runtime access depends on AMD display register helpers that accept register addresses plus mask/shift metadata, such as the `REG_GET`, `REG_SET`, and register-update macro families used throughout display code.
- The naming and field layout are generated ASIC contracts. Their authoritative source is outside this chunk, likely the AMD register database used to generate `asic_reg` headers.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a shift or mask can make a later register update touch the wrong field while still compiling cleanly.
- Shift/mask pairs must stay aligned by field name. Some pairs are split by chunk boundaries: this range starts after the `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL` shifts and first masks, and ends before later `DP_SYM32_ENC3` GSP controls.
- Repeated instance blocks are vulnerable to copy/paste or generation drift. For example `VPG6`, `VPG7`, and `VPG8` have the same packet/update/status shapes, while resource code maps these HPO-side VPG blocks to stream-encoder instances.
- Wide masks such as `0xFFFFFFFFL` for spare/data payload registers and byte-lane masks for packet data are intentional. A checker must not treat broad masks as suspicious without register semantics.
- Several fields are status, pending, or clear bits. Incorrect masks can cause missed IRQ/status handling, stale pending bits, or accidental clearing of neighboring hardware state.
- The chunk does not carry type information. Macro consumers assume values fit the expected integer type and are compatible with generated register helper tables.
- Because this is a generated hardware ABI header, manual edits are high risk unless regenerated and validated against the matching offset header and ASIC register specification.

## Unresolved Cross-Chunk References

- Lines before 39881 contain earlier `DP_DPHY_SYM320` fields and the missing beginning of `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, including its shifts and first masks.
- Lines after 42098 contain the rest of `DP_SYM32_ENC3` GSP controls and likely additional instance-3 SDP/audio/video fields, plus later register families and the closing include guard.
- This chunk cannot verify that every shift/mask macro has a matching offset macro in `dcn_3_5_1_offset.h`; that requires cross-file generated-header analysis.
- The runtime semantics of each field depend on display core code outside this header, especially HPO DP stream encoder, VPG/APG, metadata, DPHY, CRC, and resource-construction paths.
- The generator inputs and ASIC documentation that explain field encodings, legal values, reset values, and side effects are not present in the requested line range.
