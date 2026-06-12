# Chunk Research: chunk_08c634c0a968_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 29770-32191

## Scope

This chunk is a generated AMD DCN 3.0.1 register field shift/mask header segment. It contains C preprocessor `#define` constants only; there are no functions, structs, enums, or executable statements. The visible range contributes 2,168 `#define` lines grouped under 236 register comments.

The range starts in the middle of the DIG0 display encoder block at the final visible mask for `DIG0_DIG_VERSION`, then completes `DIG0_DIG_LANE_ENABLE` and `DIG0_FORCE_DIG_DISABLE`. It then covers these address blocks:

- `dce_dc_dio_dp0_dispdec`: the full visible DP0 DisplayPort register-field family from `DP0_DP_LINK_CNTL` through `DP0_DP_GSP_EN_DB_STATUS`.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`: VPG1 generic packet access/data, generic-subpacket frame/immediate update controls, status, memory power, ISRC, and MPEG info registers.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`: AFMT1 VBI/audio/infoframe/IEC60958/ramp/CRC/status/memory-power field definitions.
- `dce_dc_dio_dig1_dme_dme_dispdec`: DME1 control and memory control fields.
- `dce_dc_dio_dig1_dispdec`: DIG1 frontend/backend, HDMI, AFMT bridge, CRC, test pattern, FIFO, metadata, generic packet, audio clock regeneration, TMDS, lane-enable, and force-disable fields.
- `dce_dc_dio_dp1_dispdec`: the beginning of the DP1 DisplayPort field family from `DP1_DP_LINK_CNTL` through the first half of `DP1_DP_GSP8_CNTL`.

The chunk ends mid-register: it includes `DP1_DP_GSP8_CNTL__DP_MSO_SEC_GSP8_ENABLE_MASK` but not the remaining masks for `DP1_DP_GSP8_CNTL`, which continue after line 32191.

## APIs And Data Defined

This header exposes macro names consumed by AMDGPU display code through register access helper tables/macros. Each register field generally has two constants:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset within a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask for the same field.

The macros are compile-time constants, mostly hexadecimal literals with an `L` suffix for masks. They do not allocate storage and do not provide type-safe APIs.

Major field groups visible in this chunk include:

- DP0/DP1 link and stream control: link-training status, embedded-panel mode, pixel encoding/depth/combine, lane count, stream enable/status/deferred disable, timing M/N generation, VBID/MSA placement, interrupt status, and double-buffer controls.
- DP DPHY controls: FEC status/enables, scrambler and 8b/10b controls, training pattern symbols, PRBS settings, CRC controls/results, MST CRC controls/status, fast-training timing and lanes, bit/serial swap controls, and HBR2 pattern controls.
- DP secondary-data and metadata controls: SEC packet enable/update/send/immediate flags, audio timestamp/N/M readbacks, generic subpacket send controls `GSP0..GSP11`, line-number programming, PPS flags, metadata packet transmission, and GSP enable double-buffer status.
- Multi-stream and compression support: MSE rate/link timing, slot allocation table entries and statuses, MSO controls, DSC enable and bytes-per-pixel fields.
- HDMI/DIG1 support: HDMI mode/deep-color/packetization controls, generic packet transmit/update controls, audio sample packet controls, ACR packet N/CTS values and status, guard-band/control bits, TMDS control characters, TMDS DC balancer fields, DIG frontend/backend source/output/pixel-rate controls, CRC/test-pattern fields, FIFO status, and lane enables.
- VPG1/AFMT1/DME1 support: generic packet memory access, GSP update policy, audio/VBI packet enablement, IEC60958 channel-status bytes, audio CRC/ramp generation, MPEG/ISRC metadata, DME memory power state, and HDCP/control-message related DME bits.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior appears only when other driver code uses these macros to read, mask, shift, compose, or update MMIO register values.

The implied control patterns are typical AMD display register programming sequences:

1. Select a register from the paired offset/address header.
2. Use a `__SHIFT`/`_MASK` pair from this header to encode a field value or decode a hardware status bit.
3. Write control bits or poll status bits for link training, stream enable/disable, packet send completion, CRC validity, double-buffer update state, audio/metadata packet timing, MST slot allocation, DSC/MSO state, or HDMI/TMDS operation.

Because this file defines only field positions, all ordering requirements, waits, locks, and error handling are outside the requested range.

## State And Data Effects

The macros themselves have no state and cause no side effects. They affect driver state indirectly by defining the bit layout used for:

- Hardware control writes, such as enabling video streams, DPHY FEC/scrambling/PRBS/CRC, secondary-data packets, MSO/DSC, ALPM sleep/standby requests, HDMI packet paths, AFMT audio, TMDS lanes, and DME control paths.
- Hardware status reads, such as link-training completion/status, stream status, FIFO overflow, CRC result validity, send-pending/send-active/deadline-missed flags, DB pending/taken flags, SAT status, and lane/power memory state.
- Packet scheduling state, including line-number fields, immediate/frame-update controls, double-buffer disable/status fields, and send-in-idle/send-any-line policy fields.

Correct values are critical because most fields represent packed hardware register bits. A wrong mask or shift can write neighboring bits in the same register or decode a status value incorrectly.

## Dependencies

This chunk depends on the larger generated register-header scheme:

- Actual register addresses/offsets are not defined here; for this ASIC family they are paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`.
- Consumers are AMDGPU DC/display code that includes ASIC-specific `*_sh_mask.h` files and uses generated register access macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent local wrappers.
- The naming convention links fields in this file to register names in offset headers and to table initializers in DCN resource/register-list code. The visible `DP0_`, `DP1_`, `DIG1_`, `VPG1_`, `AFMT1_`, and `DME1_` prefixes imply instance-specific use by display pipe/link programming paths.
- Hardware semantics are external to this header and come from the DCN 3.0.1 display IP specification or the generator that produced the file.

No preprocessor conditionals are visible in this chunk, so all macros in the range are unconditionally available once the header is included.

## Risks And Invariants

- The chunk boundaries are not semantically independent. Line 29770 is the mask half of `DIG0_DIG_VERSION`, whose register comment and shift are before this range; line 32191 cuts off `DP1_DP_GSP8_CNTL` before its remaining masks.
- `__SHIFT` and `_MASK` constants must stay paired. For example, a field shifted at bit 0 should correspond to the low bits in its mask, while line-number fields commonly occupy bits 16-31 with `0xFFFF0000L`.
- Instance symmetry is an invariant. DP1 definitions largely mirror DP0 definitions with only the prefix changed; accidental divergence between corresponding DP0 and DP1 masks would cause instance-specific bugs.
- Several control registers pack many one-bit command/status fields close together, especially `DP*_DP_SEC_CNTL*`, `DP*_DP_GSP*_CNTL`, `VPG1_VPG_GSP_*_UPDATE_CTRL`, and `DIG1_HDMI_GENERIC_PACKET_CONTROL*`. Any typo can affect unrelated packet sends, acknowledgements, or interrupt/status bits.
- Some field names end in `_MASK` as part of the hardware field name, producing macro names like `...__DP_STEER_OVERFLOW_MASK_MASK`. Code generation and search tooling must distinguish the field name from the final mask suffix.
- Many fields are command/status handshakes (`*_SEND`, `*_PENDING`, `*_ACTIVE`, `*_DEADLINE_MISSED`, `*_ACK`, `*_CLR`). The header cannot express write-one-to-clear, sticky, read-only, or timing semantics; consumers must know those rules elsewhere.
- The macros use untyped integer constants. Call sites must avoid shifting values into fields without masking/range checking, especially for multi-bit fields such as timing parameters, line numbers, audio values, SAT entries, M/N values, and generic packet controls.

## Unresolved Cross-Chunk References

- The complete `DIG0_DIG_VERSION` definition starts before this chunk.
- The remaining masks for `DP1_DP_GSP8_CNTL` and subsequent DP1 registers continue after this chunk.
- The address definitions in `dcn_3_0_1_offset.h` and any register-list structs that bind these masks to driver register accessors are outside this range.
- The generator source, if any, and the authoritative hardware register specification are not visible here.
- Runtime users that program DP link training, HDMI/TMDS, VPG/AFMT/DME packets, DSC/MSO, ALPM, CRC, or metadata paths are outside the chunk, so this report cannot verify which visible fields are actively used by the driver.
