# Chunk Research: chunk_c5b9dc741e9b_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Line range: 29893-32319

## Scope

This chunk is a generated-style register bitfield header segment for AMD DCN 1.0 display hardware. It contains only preprocessor constants: `#define` entries for field `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, storage definitions, inline helpers, or executable statements in this line range.

Within the requested range, there are 2165 `#define` lines: 1085 shift-like macros and 1080 mask-like macros. The small mismatch is because the chunk starts and ends in the middle of register definitions, so some matching mask or shift counterparts are outside this slice.

## API Surface

The API exposed by this chunk is the macro namespace used by AMDGPU display code to address register fields through generic register helpers and generated register tables. Each macro follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually with an `L` suffix.
- Fields whose hardware name already ends in `MASK` produce names such as `...__AUX_SW_DONE_MASK_MASK` and shift names such as `...__AUX_SW_DONE_MASK__SHIFT`.

Major register groups visible in this chunk:

- `DP_AUX5_AUX_GTC_SYNC_STATUS` tail fields at lines 29893-29927.
- Full `DP_AUX6_*` AUX-channel block at lines 29930-30232, including software AUX transactions, link-service reads, arbitration, interrupts, PHY TX/RX control/status, and GTC sync status/error fields.
- `DIG0_*` encoder block at lines 30234-31022, covering digital front end, HDMI packet/status/control fields, audio formatter fields, TMDS fields, lane enable, and generic infoframe/VBI packet update controls.
- `DP0_*` DisplayPort block at lines 31023-31590, covering DP link, pixel format, MSA, stream control, PHY training/scrambling/CRC, secondary-data packets, MST/MSE/MSO controls, DSC control, and DB/update controls.
- `DIG1_*` encoder block at lines 31591-32319, mirroring the DIG0 HDMI/AFMT/TMDS/front-end/back-end macro set through the beginning of `DIG1_AFMT_VBI_PACKET_CONTROL1`.

Representative register-field areas:

- AUX6 control state: `AUX_EN`, `AUX_RESET`, `AUX_RESET_DONE`, HPD selection, low-speed read, deglitch, and mode-detect fields.
- AUX6 transaction state: `AUX_SW_GO`, write byte count, start delay, SW/LS done/request status, timeout states, overflow, HPD disconnect, invalid start/stop/sync, reply byte count, and arbitration status.
- AUX6 ownership/arbitration state: SW and DMCU request/done bits, including aliases where `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask.
- HDMI/DIG audio-video packet state for DIG0/DIG1: HDMI enable/status, audio packet enable, ACR packet controls and status, VBI/infoframe/generic packet controls, guard-band and deep-color control, AFMT audio packet controls, ISRC/MPEG/generic payload words, IEC 60958 channel-status words, ramp/test/audio CRC controls, and AFMT clock state.
- DP0 stream/link state: link enable, link training pattern, lane count, enhanced framing, stream enable, DP pixel encoding/component depth, MSA timing and misc fields, VBID fields, DP SEC/GSP packet controls, MST MSE allocation slots, MST status, MSO controls, and DSC enable.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time expansion:

1. Driver C files include `dcn_1_0_offset.h` and this `dcn_1_0_sh_mask.h`.
2. Register table macros in DCN/DCE display code combine register offsets with the shift/mask constants from this file.
3. Generic helpers such as register read/modify/write code use the shift/mask constants to pack, unpack, set, poll, or clear hardware fields.

Because the constants are purely declarative, any behavioral effect is downstream in consumers that write or read the named hardware registers.

## State Model

The chunk describes hardware state rather than C state. Notable state categories include:

- AUX transaction state: software/low-speed request and done bits, reply byte counts, timeout/error indicators, HPD disconnect status, GTC sync lock/error status, and PHY TX/RX calibration/status fields.
- AUX ownership state: arbitration priority, queued request suppression, and SW/DMCU use/done register ownership bits.
- HDMI and AFMT packet state: packet enable/update/pending bits, generic packet conflict/lock fields, audio infoframe/MPEG/ISRC payload bytes, ACR N/CTS values and readbacks, and audio CRC/ramp/test controls.
- DIG/TMDS encoder state: front-end source selection, digital mode, output enable/status, CRC controls/results, FIFO overflow/underflow, TMDS control character generation, DC balancer, lane enables, and back-end enable/symclk state.
- DisplayPort stream state: DP link and PHY configuration, stream timing, MSA/VBID fields, training/scrambling/CRC status, secondary-data packet controls, MST/MSE/MSO allocation and status, DSC control, and double-buffer update controls.

Many fields are write-one-to-clear or update-trigger style by naming convention, such as `*_ACK`, `*_CLEAR`, `*_UPDATE`, `*_FRAME_UPDATE`, and `*_IMMEDIATE_UPDATE`; the header only supplies bit positions and masks, so exact side effects must be confirmed in consuming code or hardware docs.

## Dependencies

Direct dependencies are preprocessor-level:

- Consumers must include this header with the matching `dcn_1_0_offset.h` register-address header. The shift/mask macros are useful only when paired with the corresponding `mm...` address macros.
- The macro names are part of the generated AMD ASIC register contract; code generally depends on exact spelling, including duplicated/generated forms such as `_MASK_MASK`.
- Include users visible elsewhere in the repository include DCN 1.0 IRQ, GPIO translation/factory, and resource setup code under `sources/linux/drivers/gpu/drm/amd/display/dc/...`. These files include both `dcn/dcn_1_0_offset.h` and `dcn/dcn_1_0_sh_mask.h`.
- Higher-level dependencies are display subsystems that program AUX/DDC, HDMI, DisplayPort, stream encoder, audio formatter, MST/MSO, and TMDS state through register-helper macros.

The chunk itself has no include directives and no internal dependency ordering beyond macro availability at compile time.

## Risks

- Bit position or mask drift is high impact: a wrong value silently redirects writes/reads to the wrong hardware bit and can break link training, AUX transactions, HDMI/DP packets, audio formatting, interrupt handling, or display bring-up.
- Chunk boundaries split register definitions. `DP_AUX5_AUX_GTC_SYNC_STATUS` starts before this range, and `DIG1_AFMT_VBI_PACKET_CONTROL1` continues after this range; validating completeness requires adjacent chunks.
- Generated alias fields intentionally share bit positions and masks, for example pending/use request aliases in AUX arbitration. Cleanup or deduplication tools could incorrectly remove aliases that are semantically meaningful to consumers.
- Fields whose names include `MASK` create macros ending in `_MASK_MASK`; style-based linters or mechanical transformations may misinterpret these as duplicates or typo artifacts.
- Many blocks are repeated for instances (`DIG0` and `DIG1`; DP/AUX instance numbering). Bulk edits risk changing one instance but not its mirror, causing asymmetric behavior across display engines.
- The macro values use 32-bit masks with an `L` suffix. Consumers should avoid assumptions about signedness or width when composing values, especially for high-bit masks such as `0x80000000L`.
- Because this is generated hardware metadata, ordinary unit tests may not catch value regressions. Compile-only checks catch missing names, but not wrong numeric constants.

## Unresolved Cross-Chunk References

- The chunk begins with only the tail of `DP_AUX5_AUX_GTC_SYNC_STATUS`; earlier shift definitions for fields such as done/request/timeout-state are outside this range.
- The chunk ends inside `DIG1_AFMT_VBI_PACKET_CONTROL1`; remaining shift fields and the matching masks for this register are expected in the next chunk.
- This range only contains shift/mask macros. Corresponding register address macros are in `dcn_1_0_offset.h`, not in this source slice.
- Whole-file structure, include guards, copyright/license text, and any generator provenance are outside this chunk.
- Downstream behavior for write-one-to-clear, update-pending, lock, and double-buffer fields must be resolved from consumers or hardware documentation; names in this chunk make those semantics visible but do not define them.
