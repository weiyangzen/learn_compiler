# Chunk Research: chunk_0aebfdec1623_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 47062-49492

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 shift/mask header for AMD display hardware registers. It contains C preprocessor `#define` constants only: every visible API item is a bitfield shift macro named `...__SHIFT` or a corresponding bit mask macro named `..._MASK`.

The range starts inside the `DC_PERFMON19_PERFCOUNTER_STATE` field list and ends inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`. Within those boundaries it covers complete or mostly complete field definitions for DSC encoder instances 1 and 2, DC performance monitors 19-22, HPO top/stream mapper blocks, HDMI and DisplayPort audio/metadata/video packet generator blocks, DP stream encoder 0, APG0, DME5/DME6, VPG5/VPG6, and the beginning of the DP SYM32 encoder 0 SDP generic stream packet control bank.

The chunk has no include guards, structs, enums, functions, inline helpers, or executable statements. It contributes about 2,147 `#define` lines across 227 visible register prefixes.

## APIs And Data Defined

- `DC_PERFMON19` through `DC_PERFMON22` field macros define common performance counter controls: counter event selection, active/off state, interrupt enable/status/ack, run-enable start/stop selectors, counted value readback, high/low counter value fields, and per-counter state fields. `DC_PERFMON19_PERFCOUNTER_STATE` is only partially visible because the chunk begins after its first fields.
- `DSCC1` and `DSCC2` macros describe DSC compressor configuration and status fields. Each instance includes slice geometry, alternate ICH encoding, rate-control buffer model sizing, double-buffer update status, overflow/underflow interrupt status and enable bits, DSC PPS configuration registers 0-22, memory power controls, squared/max error counters, rate buffer fullness counters, and debug bus rotation fields.
- `DSCCIF1` and `DSCCIF2` macros define DSC compressor input-interface fields: input pixel format, bits per component, underflow recovery/status/interrupt enable, double-buffer update pending, and picture width/height.
- `DSC_TOP1` and `DSC_TOP2` macros expose top-level DSC clock and debug fields: DSC clock enable, DISPCLK/DSCCLK register-gate disable, debug enable, and test clock mux selection.
- `HPO_TOP` and `DP_STREAM_MAPPER` macros cover high-performance output clock gating and link mapping. Visible fields include HPO clock gate controls for DISPCLK, SOCCLK, DP stream clock, HDMI stream/char clocks, SYMCLK32 LE/SE, test clock selection, HPO IO enable, and four stream mapper link-target registers.
- `AFMT5` macros define HDMI audio formatter fields for VBI packet limits, audio packet layout/channel enable/stream ID, infoframe payload/checksum fields, IEC 60958 channel-status fields, audio CRC controls/result, ramp generator controls, FIFO/status bits, source select, and memory power state.
- `DME5` and `DME6` macros define metadata engine control and memory power fields: engine enable, stream type, HUBP requestor ID, double-buffer pending/taken/clear/disable status, transmission missed status/clear, and DME memory low-power controls.
- `VPG5` and `VPG6` macros define video packet generator access/data registers, GSP frame and immediate update controls for generic packets 0-14, conflict/lock status, memory power controls, ISRC data access, and MPEG infoframe payload/update fields.
- `DP_STREAM_ENC0` macros define DP stream encoder clock, input mux, audio source mux, FIFO status/control, and spare fields.
- `APG0` macros define DP audio packet generator reset/status, stream ID/channel count override, debug generator controls, audio packet source, CRC controls/result, FIFO/audio enable status, memory power, and spare fields.
- `DP_SYM32_ENC0` macros define SYM32 encoder control/reset, video FIFO control, MSA and pixel-format double-buffer controls, pixel format fields, MSA data registers 0-8, HBLANK minimum symbol width, and SDP/GSP controls 0-14. GSP controls 0-13 are complete in this chunk; `GSP_CONTROL14` is incomplete at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by display driver code and register-table construction macros.

The typical consuming flow is:

1. DCN 3.1.2 code includes this header together with the matching register offset header.
2. Register lists paste a register prefix and field name into macros such as `REG__FIELD__SHIFT` and `REG__FIELD_MASK`.
3. MMIO helper macros use the shift and mask to encode, update, or decode fields in hardware registers.
4. Driver paths for DSC programming, performance counter setup, HPO stream routing, HDMI/DP audio packet generation, metadata packets, VPG generic packets, and DP SYM32 stream encoding indirectly depend on these constants.

Because this is a generated field-definition header, it changes control flow only indirectly: an incorrect mask or shift causes later register writes to set the wrong bits, potentially changing hardware state, status polling, interrupt behavior, or packet generation.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that determine how consumers pack and unpack 32-bit hardware register fields.
- Visible hardware state controlled by consumers includes DSC PPS and rate-control configuration, DSC input underflow handling, DSC memory low-power state, DC performance counter run/interrupt state, HPO clock gating, HPO stream-to-link mapping, HDMI/DP audio packet metadata, audio CRC/ramp/debug generation, metadata engine double-buffering, VPG generic packet update triggers, DP stream encoder FIFO/reset/clock state, and SYM32 encoder video/SDP packet state.
- Status and acknowledgement fields are mixed with control fields in several registers. Examples include perfmon interrupt status/ack bits, DSCC overflow/underflow status plus interrupt enables, AFMT/APG FIFO overflow status/clear bits, DME missed/taken clear bits, and VPG/SYM32 pending or deadline-missed bits.
- Repeated instances are state-isolated by prefix (`DSCC1` versus `DSCC2`, `VPG5` versus `VPG6`, `DME5` versus `DME6`, `DC_PERFMON20` versus `DC_PERFMON21`), even when their field layouts are intentionally identical.

## Dependencies

- The matching offset header for address locations is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Consumers depend on AMD display register helper macros that combine offset, mask, and shift definitions for MMIO reads/writes and register updates.
- The field names and layouts are tied to DCN 3.1.2 ASIC register specifications. Neighbor generated headers for other DCN revisions may look similar but are separate hardware contracts.
- DSC-related consumers also depend on Display Stream Compression PPS packing logic and resource code that decides slice geometry, bits per pixel/component, chunk size, rate-control thresholds, and range parameters.
- HPO/DP/HDMI consumers depend on stream encoder, audio formatter/APG, VPG, DME, and link-mapper code outside this header to decide when to program update, pending, reset, clock, and packet fields.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting register access code will fail to compile if a register prefix, field name, `__SHIFT`, or `_MASK` suffix changes.
- Shift/mask pairs must remain consistent. A mask that no longer matches its shift, width, or register field silently corrupts MMIO field updates.
- The generated layouts use repeated register families. Copy/paste or generator errors between `DSCC1`/`DSCC2`, `VPG5`/`VPG6`, `DME5`/`DME6`, and `DC_PERFMON20`/`21`/`22` would compile but program the wrong instance semantics.
- Some fields represent write-one-to-clear, pending, or status behavior rather than plain configuration. Generic update helpers must preserve the documented access semantics; this header does not encode read/write/clear policy.
- Multi-field registers require preserving unrelated bits. For example DSC PPS registers pack several DSC parameters into one 32-bit word, and GSP controls pack enable, trigger, pending, payload-size, SOF-reference, and line-number fields together.
- Chunk-local validation is incomplete at both ends. The first register is already in progress at line 47062, and the last register continues after line 49492.
- Manual edits are high risk because this file is generated-style ASIC data. Correctness should be checked against the authoritative register database or regenerated output, not inferred from neighboring-looking blocks alone.

## Unresolved Cross-Chunk References

- Lines before 47062 contain the beginning of `DC_PERFMON19_PERFCOUNTER_STATE` and earlier `DC_PERFMON19` definitions, including the comments and shift/mask pairs that make the visible tail complete.
- Lines after 49492 contain the remaining `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` masks and likely later SYM32 encoder registers, so this chunk cannot validate the full GSP control bank.
- The actual register offsets, base indexes, and address-block structure are in the matching offset header, outside this chunk.
- The runtime code that programs these fields is outside this range. Field semantics such as reset ordering, double-buffer commit timing, interrupt acknowledgement, and low-power programming policy must be resolved in the relevant DCN 3.1.2 display implementation files.
- The generator or source register database is not visible here, so repeated values, reserved gaps, and field availability differences cannot be proven from this chunk alone.
