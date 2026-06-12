# Chunk Research: chunk_de0bdb8bdb67_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 27408-29769

## Scope And Role

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, include directives, conditional compilation, or executable control flow are introduced in this range.

The visible API surface is a set of `#define` symbols named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and bit masks for MMIO register fields. They are consumed by AMDGPU/DC display register helper macros and code that composes, extracts, or updates register fields.

Within this range there are 2,176 `#define` entries, covering 1,084 `__SHIFT` constants, 1,092 `_MASK` constants, and 162 visible register names. The small mismatch is caused by chunk boundaries and generated field coverage rather than local logic.

## Register Groups

### DC_PERFMON16 tail

The range begins in the middle of `DC_PERFMON16_PERFCOUNTER_STATE`. Lines 27408-27431 complete the upper counter-state fields for counters 4-7 and include masks for counters 0-7. The corresponding shifts for counters 0-3 are immediately before this chunk.

Lines 27432-27500 define additional `DC_PERFMON16` performance monitor registers:

- `PERFMON_CNTL` exposes perfmon state, report count, count-off logic, count-off interrupt enable/status/ack.
- `PERFMON_CNTL2` exposes count-off interrupt type, perfmon clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC` exposes per-counter interrupt status and ack bits for counters 0-7 plus high bits of the current value.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose low/high readback fields and read selector bits.

These macros are state descriptors for performance counter programming. Code using them must preserve status/ack semantics and avoid assuming that all fields are writable.

### DP_AUX0 through DP_AUX3

Lines 27502-28853 define four repeated DisplayPort AUX controller address blocks:

- `dce_dc_dio_dp_aux0_dispdec`
- `dce_dc_dio_dp_aux1_dispdec`
- `dce_dc_dio_dp_aux2_dispdec`
- `dce_dc_dio_dp_aux3_dispdec`

Each block has the same visible register pattern with an instance prefix `DP_AUX0`, `DP_AUX1`, `DP_AUX2`, or `DP_AUX3`:

- `AUX_CONTROL`: enable/reset, reset-done, link-service read, update disable, HPD disconnect behavior, mode-detect enable, HPD selection, impedance calibration request, test/deglitch/spare bits.
- `AUX_SW_CONTROL`: software transaction start, link-service read trigger, start delay, write-byte count.
- `AUX_ARB_CONTROL`: AUX register arbitration priority/status and ownership request/done bits for software and DMCU users. Some request and pending names intentionally alias the same bit position and mask.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/status/ack/mask bits.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: transaction reply/status, timeout, HPD disconnect/receive-detect, byte count, done, sync phase, and invalid stop indicators.
- `AUX_SW_DATA` and `AUX_LS_DATA`: 32-bit data payload registers.
- `AUX_DPHY_*`: transmit reference, transmit control, receive control, and transmit/receive status fields.
- `AUX_GTC_SYNC_*`: global time-code sync control, error control, controller status, and sync status fields.
- `AUX_PHY_WAKE_CNTL`: AUX PHY wake control/status fields.

The repeated structure is important for generated per-instance register access tables. Any consumer should select the instance through the register address/header layer, then use the same field semantics for each AUX channel.

### VPG0

Lines 28854-29034 define `dce_dc_dio_dig0_vpg_vpg_dispdec` video packet generator fields:

- Generic packet access/data registers for direct packet payload access.
- `VPG_GSP_FRAME_UPDATE_CTRL` and `VPG_GSP_IMMEDIATE_UPDATE_CTRL`, each with enable, line reference, priority, send, pending, missed-deadline, any-line, per-slot line reference, and line-number fields for generic stream packets 0-14.
- Generic status, memory power state/force/disable, ISRC1/2 access/data, and MPEG info registers.

These fields describe packet scheduling state for secondary data packets. The send/pending/deadline fields imply hardware-managed state transitions, but this header only exposes the bit layout.

### AFMT0

Lines 29035-29196 define `dce_dc_dio_dig0_afmt_afmt_dispdec` audio formatter fields:

- VBI and audio packet controls.
- HDMI/audio infoframe fields, including speaker allocation, channel count, coding type, sample size/frequency, level shift, downmix inhibition, and checksum.
- IEC 60958 channel-status fields and valid/channel-number bits.
- Audio CRC control/result, ramp controls, AFMT status, audio packet control, infoframe update, audio source select, and AFMT memory power control.

These macros support HDMI/DP audio packet formatting and status handling. Fields with `ACK`, `STATUS`, `OVERFLOW`, or `CHG` names should be treated as hardware status/ack bits by the higher-level driver code.

### DME0

Lines 29197-29223 define `dce_dc_dio_dig0_dme_dme_dispdec` metadata engine fields:

- `DME_CONTROL`: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/taken-clear/disable.
- `DME_MEMORY_CONTROL`: memory power force, disable, state, and default low-power state.

This is a compact metadata-engine register block, probably used for dynamic metadata packet handling adjacent to the DIG0 path.

### DIG0, HDMI, AFMT bridge, and TMDS

Lines 29224-29769 define the beginning of `dce_dc_dio_dig0_dispdec`, covering front-end, HDMI, TMDS, and part of DIG back-end state:

- DIG front-end/control fields: source select, stereo sync select/gate, start, bypass select, input pixel select, Dolby Vision enable/missed metadata, symbol clock status, TMDS pixel encoding, and TMDS color format.
- DIG output CRC, clock pattern, test pattern, random pattern seed, and FIFO status fields.
- HDMI metadata, general control/status, audio packet control, ACR packet control, VBI packet control, infoframe controls, generic packet controls, generic packet line scheduling, generic packet pending bits, double-buffer control, audio clock regeneration values/status, and AFMT audio clock bridge control.
- DIG back-end and enable controls: dual link, swap, RB switch, front-end source select, mode, HPD select, DIG enable, and BE symbol clock status.
- TMDS controls: sync phase, control-char output enables, feedback, stereo sync select, sync character patterns, CTL bits, DC balancer control, sync DC-balance character values.
- The chunk ends at `DIG0_DIG_VERSION__DIG_TYPE__SHIFT` without the corresponding mask, which is on the next line outside the chunk.

The HDMI generic packet controls are the densest visible portion. They define enable, continue, line, send, pending, update, frame-id, and high-bit line fields for generic packets 0-14. Some packet-control registers pack multiple packet fields into one 32-bit register, so consumers must apply the correct mask/shift pair for the intended slot.

## Control Flow And State

There is no C control flow. The effective runtime flow is external:

1. Driver code includes this header, usually through ASIC register macro layers.
2. Register helper macros use the `__SHIFT` and `_MASK` constants to encode field values into 32-bit MMIO writes or decode fields from MMIO reads.
3. Hardware state is changed or observed through those writes/reads.

The state represented here is hardware state, not C process state. Visible state classes include:

- Enable/reset and done flags for AUX and DIG blocks.
- Interrupt status, mask, and ack bits for AUX, perfmon, and AFMT paths.
- Software/hardware arbitration ownership for AUX register access.
- Payload, byte-count, reply, timeout, and invalid-stop status for AUX transactions.
- Link-service and GTC synchronization status.
- Packet scheduling state for VPG and HDMI generic packets.
- Audio formatter status, CRC, ramp, IEC 60958, and memory-power state.
- Metadata engine double-buffer state.
- DIG/HDMI/TMDS output mode, formatting, CRC/test-pattern, FIFO, and back-end enable state.

## Dependencies

This chunk depends on the larger generated register-header ecosystem:

- Address constants for the same registers are expected in the companion `dcn_3_0_1_offset.h` or adjacent generated offset header.
- Higher-level AMDGPU DC register macros are expected to concatenate or reference these names when building field operations.
- Hardware semantics come from AMD DCN 3.0.1 register specifications; this header only records bit positions and masks.
- Repeated instance blocks (`DP_AUX0` through `DP_AUX3`) depend on matching per-instance register offsets elsewhere.
- The `DIG0`, `AFMT0`, `DME0`, and `VPG0` prefixes imply this is instance 0; later chunks likely define corresponding DIG/AFMT/DME/VPG instances.

No local include dependency, macro indirection, or conditional compilation is visible in this slice.

## Risks And Edge Cases

- The chunk starts mid-register: `DC_PERFMON16_PERFCOUNTER_STATE` shifts for counters 0-3 are outside the requested range, while masks for all counters are inside. A merged report must avoid treating this chunk as the complete register definition.
- The chunk ends mid-register: `DIG0_DIG_VERSION__DIG_TYPE__SHIFT` is present, but `DIG0_DIG_VERSION__DIG_TYPE_MASK` is on line 29770 outside the chunk.
- Several generated aliases intentionally share bit positions and masks, such as AUX software/DMCU use request and pending request fields. Deduplication tools must not collapse differently named macros without confirming semantic equivalence.
- Status, ack, mask, pending, taken, clear, and done fields have side-effect-sensitive hardware semantics. This header cannot say whether a bit is write-one-to-clear, read-only, or double-buffered; users must rely on the register programming guide or driver call sites.
- The source is generated and highly repetitive. Manual edits risk breaking naming consistency across instances or mismatching shift/mask pairs.
- All values use `L`-suffixed hexadecimal constants. Consumers assuming unsigned width should account for 32-bit fields such as `0x80000000L` and `0xFFFFFFFFL` on platforms where `long` width differs.

## Unresolved Cross-Chunk References

- Preceding chunk: completes context for `DC_PERFMON16_PERFCOUNTER_STATE`, especially the comment header and lower counter-state shifts at lines 27399-27407.
- Following chunk: completes `DIG0_DIG_VERSION`, defines `DIG0_DIG_LANE_ENABLE`, `DIG0_FORCE_DIG_DISABLE`, and then continues into the `dce_dc_dio_dp0_dispdec` DisplayPort block.
- Companion generated files are needed to connect these shift/mask constants to actual register addresses and to any enum-like field values.
- Driver source outside this header is needed to identify which fields are actively programmed, which are read-only diagnostics, and which have write-clear or double-buffer sequencing constraints.
