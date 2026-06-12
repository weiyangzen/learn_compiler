# Chunk Research: chunk_e97bbf1a7db9_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 35059-37477

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for display encoder, HDMI, HDCP, TMDS, and DisplayPort hardware registers. There are no functions, structs, enums, variables, includes, executable statements, or direct MMIO offsets in this range.

The range starts inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, after earlier slot-0 through slot-3 shift definitions. It ends inside `DIG3_TMDS_CTL2_3_GEN_CNTL`, before that register's remaining shift and mask definitions. Within the requested lines there are 2,160 `#define` entries: 1,080 shift macros and 1,080 mask macros.

## APIs And Register Contracts

The exported API is the generated macro namespace consumed by AMDGPU/DC register access helpers:

- `...__SHIFT` gives the least-significant bit position for a hardware register field.
- `..._MASK` gives the raw 32-bit field mask, usually with an `L` suffix.
- Prefixes encode hardware instance and block, notably `DIG2_`, `DP3_`, and `DIG3_`.

Major visible register groups:

- `DIG2` HDMI generic packet tail: generic packet slot controls for slots 3-14, immediate-send and pending bits for slots 0-14, AVMUTE/general-control fields, per-slot line-number controls, per-slot enable double-buffer pending status, and HDMI double-buffer lock/taken/pending fields.
- `DIG2` HDMI audio and clocking: ACR CTS/N fields for 32/44/48 kHz families, ACR readback status, AFMT audio clock enable/on bits, backend clock/reset/mode fields, backend source/HPD selection, and backend enable.
- `DIG2` HDCP and TMDS: HDCP interrupt control, link0/link1 authentication status, I2C control/status, receiver-port local data windows for BKSV/RI/PJ/AKSV/AINFO/AN/V/Bcaps/Bstatus/Binfo, DP bootstrap status, HDCP clock/engine selection, and TMDS control-character, feedback, sync pattern, DC-balancer, and control-bit generator fields.
- `DP3` DisplayPort block under `dcn_dcec_dio_dp3_dispdec`: link count/rate, pixel format, MSA colorimetry/misc/timing/VBID fields, stream enable/defer/status fields, steer FIFO, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training fields, TU and pixel-format double-buffer controls, content-protection verification pattern, secondary data packet controls, DP audio M/N/timestamp fields, MST/MSE allocation and status, MSO controls, DB controls, metadata, ALPM/AUX-less ALPM, GSP8-GSP11 controls, symbol counters, and panel replay tunneling optimization controls.
- `DIG3` frontend and HDMI block under `dcn_dcec_dio_dig3_dispdec`: frontend source/stereosync/bypass controls, frontend clocks/reset/status, output CRC, clock/test/random pattern fields, FIFO control/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet fields, HDMI double-buffer controls, ACR values, AFMT audio clock, backend controls, HDCP controls/status/data windows, and TMDS fields through the start of control lanes 2/3 generation.

## Control Flow

There is no local control flow. The file order follows generated hardware block order:

1. Finish the visible tail of `DIG2` HDMI generic packet, HDMI audio/ACR, backend, HDCP, and TMDS register fields.
2. Mark an HDCP2 address block for `DIG2`; no HDCP2 field macros are visible in this exact range before the next block marker.
3. Define the `DP3` DisplayPort register field macros, including link/stream, DPHY, secondary-data, MSE/MSO, ALPM, GSP, counter, and panel replay fields.
4. Define the beginning and most of the `DIG3` display encoder/HDMI/HDCP/TMDS register field macros.
5. Stop partway through `DIG3_TMDS_CTL2_3_GEN_CNTL`.

Runtime sequencing is external. Driver code includes this header, selects a companion register offset, uses the matching shift/mask macros to pack or extract fields, performs MMIO reads/writes, polls status bits, and acknowledges or clears hardware events according to register semantics not encoded here.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes stateful hardware fields that downstream code may access:

- HDMI packet state: generic packet send/continuous/line-reference/update-lock controls, immediate-send request and pending bits, packet line numbers, enable double-buffer pending status, and HDMI DB lock/taken/pending/vupdate state.
- HDMI audio/video control state: AVMUTE, packing/default phase, ACR CTS/N values and readbacks, AFMT audio clock state, HDMI status flags, audio/ACR/VBI/infoframe control, metadata packet control, scrambling/deep-color/error flags, and FIFO error status.
- DIG encoder state: frontend source selection, stereosync gate, digital bypass, frontend/backend clocks and soft resets, backend source/HPD selection, output CRC, test pattern, clock pattern, random pattern seed, FIFO readiness/overflow/underflow, and backend enable.
- HDCP state: authentication success/failure interrupts, ACK/mask fields, link0/link1 authentication status, I2C transfer request/done/error/retry state, deauthentication triggers, receiver local data mirrors, DP bootstrap status, HDCP clocks, and engine selection.
- TMDS state: sync phase, control-character enablement, feedback selection/delay, stereosync control selection, sync character patterns, CTL bits, DC-balancer controls, DC-balance characters, and generated control-lane data selection/delay/invert/modulation/feedback/pattern fields.
- DP3 link state: stream enable/status, pixel format, TU overflow/size, M/N video timing, link framing, DPHY FEC/scrambler/training/test/CRC/fast-training controls, secondary packet transmission/collision/deadline state, audio M/N/timestamp, MST/MSE slot allocation and encryption flags, MSO mode/slice controls, ALPM and AUX-less ALPM handshakes, GSP8-GSP11 packet controls, symbol counters, and panel replay tunneling optimization.

Some fields are command, sticky status, or handshake bits rather than passive configuration. Names such as `*_SEND`, `*_PENDING`, `*_ACK`, `*_CLR`, `*_TAKEN`, `*_LOCK`, `*_DISABLE`, `*_STATUS`, `*_DONE`, and `*_DEADLINE_MISSED` imply access side effects that must be supplied by hardware documentation and external driver code.

## Dependencies

- This header slice depends only on the C preprocessor and the file-level generated-header context outside the requested lines.
- The macros must be paired with companion DCN 4.1.0 register address/base-index definitions, likely from the matching generated `dcn_4_1_0_d.h` style header. This chunk provides bit layouts but no MMIO addresses.
- Consumers are AMDGPU/DC display register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction macros, or equivalent MMIO read/write paths.
- Semantic correctness depends on AMD DCN 4.1.0 ASIC register metadata. Reset values, valid enum values, access permissions, reserved bits, write-one-to-clear behavior, and ordering constraints are not represented in this file.
- Repeated hardware instances depend on prefix consistency. The `DIG2` and `DIG3` definitions are parallel encoder instances, while `DP3` is the DisplayPort instance associated with the third DP block.

## Risks And Invariants

- Boundary risk: the chunk is not self-contained. It starts after the beginning of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` and ends before completing `DIG3_TMDS_CTL2_3_GEN_CNTL`.
- Every `SHIFT` and `MASK` pair must agree on offset and width. A wrong value compiles cleanly but can corrupt adjacent register fields during read-modify-write operations.
- Repeated slot fields are visually dense. HDMI generic packet slots 0-14, DP GSP slots 0-11, MSE SAT sources 0-5, and HDCP link0/link1 data windows are easy to mis-index in manual edits or usage sites.
- Repeated encoder blocks should remain structurally consistent between `DIG2` and `DIG3` where hardware metadata says they are equivalent. Apparent divergence should be checked against adjacent chunks before assuming an intentional hardware difference.
- Command and acknowledge fields can have side effects on write. Treating `ACK`, `CLR`, `SEND`, `DEAUTHENTICATE`, `RESET`, `UPDATE`, or `TAKEN_CLR` bits as ordinary cached configuration can drop events, prematurely clear status, or trigger hardware transactions.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFFF00000L` rely on callers using suitable register-width integer types. Ad hoc signed arithmetic or tooling can misinterpret these constants.
- Manual edits are high risk because the file appears generated and feeds low-level display hardware programming paths.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, including its register comment and earlier slot shift definitions before `HDMI_GENERIC3_CONT`.
- The following chunk contains the remaining `DIG3_TMDS_CTL2_3_GEN_CNTL` shift/mask definitions after `TMDS_CTL3_FB_SYNC_CONT`, plus subsequent `DIG3` TMDS/DIG fields.
- The `dcn_dcec_dio_dig2_hdcp2_hdcp2_dispdec` address-block marker is visible, but any concrete HDCP2 field definitions for that block are outside this exact range.
- Register offsets, base-index macros, and address-block base definitions are outside this mask header slice, so this chunk alone cannot map any field to an MMIO address.
- Runtime usage sites are outside this header. They are required to determine which fields are actively used by DCN 4.1.0 display bring-up, HDMI packet programming, HDCP authentication, DP link training, MST/MSO allocation, ALPM handling, and panel replay.
- Hardware metadata is outside the chunk; valid field values, reset defaults, access modes, and side-effect rules remain unresolved.
