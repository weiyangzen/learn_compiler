# Chunk Research: chunk_af5c8578ab32_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 46834-49228

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains only preprocessor constants for hardware bitfields, using the naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, include directives, or executable C statements in this range.

The requested range contains 2,175 `#define` lines across 202 visible register groups: 1,088 shift macros and 1,087 mask macros. The one-definition imbalance is caused by the final partial `BL_PWM_CNTL` register, where only `BL_ACTIVE_INT_FRAC_CNT__SHIFT` is visible before the chunk ends.

The slice begins in the late `DP4` DisplayPort block at `DP4_DP_MSO_CNTL1`, covers the full `DIG5` pipeline instance and the full `DP5` DisplayPort instance, then enters DCIO link/panel infrastructure through `DC_GENERICA`, `DC_GENERICB`, `UNIPHY[A-F]`, `LVTMA_PWRSEQ_*`, and the first field of `BL_PWM_CNTL`.

## APIs And Exports

The API surface is compile-time register-field metadata consumed by AMD display register helpers. The macros do not access hardware by themselves; they supply bit positions and masks for read-modify-write, field extraction, polling, and acknowledgement code elsewhere.

Major macro families visible in this chunk:

- `DP4_*` tail fields: MSO secondary-packet enable bits, DSC mode/slice-width controls, generic secondary packet send/pending/deadline/line controls, double-buffer status, MSA/VBID override bits, metadata transmission, DSC bytes-per-pixel, ALPM sleep/standby controls, and GSP8-GSP11 send/line/status masks.
- `VPG5_*`: video packet generator instance 5 fields for generic packet access/data, frame and immediate update controls for generic stream packets 0-11, generic status, memory power control, ISRC data access, and MPEG info payload bytes.
- `AFMT5_*`: audio formatter instance 5 fields for VBI/audio packet enables, HDMI audio infoframe payload bytes, IEC 60958 channel-status words, audio CRC control/result, ramp controls, AFMT status, audio source select, infoframe control, and AFMT memory power state.
- `DME5_*`: display metadata engine controls, including enable, output select, input pixel format select, metadata line/field/ubuf controls, dynamic metadata mode, memory power, and clock gate disable.
- `DIG5_*`: digital encoder instance 5 fields for front-end selection, stereosync/start controls, Dolby Vision and symbol-clock/TMDS input controls, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packets, guard-band and data-island controls, AFMT and TMDS back-end controls, lane enable, version, and forced disable.
- `DP5_*`: DisplayPort instance 5 fields for link count/rate, pixel format, MSA colorimetry/misc/timing/VBID, stream control and interrupts, steer FIFO, DPHY training/symbol/scrambler/PRBS/CRC/MST/FEC/fast-training controls, secondary data/audio/framing/timestamp packets, MST MSE rate/slot allocation and status, MSO controls, DSC, metadata transmission, ALPM, GSP8-GSP11, and DB controls.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`: generic DCIO output, enable, mask, and clock/reference-clock selection fields.
- `UNIPHY[A-F]_*`: repeated PHY link-control and channel-crossbar fields for pixel-valid reset, minimum low duration, per-channel inversion, lane stagger delay, HPD-gated link enable mask, channel source selection, and crossbar link enable.
- `DCIO_WRCMD_DELAY` and `DC_PINSTRAPS`: write-command delay fields for DCRXPHY/ZCAL/UNIPHY and static pinstrap fields for audio, connectivity, CCBYPASS, and SMS enable.
- `LVTMA_PWRSEQ_*` and partial `BL_PWM_CNTL`: panel power-sequencer enable/target/current-state/done/delay/reference-divider controls plus the first visible backlight PWM active counter field.

## Control Flow

There is no software control flow in the chunk. The ordering is generated hardware-description order, separated by comments naming registers and address blocks.

The field names imply several hardware programming flows that live outside this header:

1. `VPG5`, `AFMT5`, `DME5`, and `DIG5` fields are programmed as part of enabling a digital output stream, packet generation, audio infoframes, metadata, test patterns, and TMDS/HDMI back-end behavior.
2. `DP5` fields support DisplayPort link setup, link training, stream timing, M/N audio and video parameters, secondary packet scheduling, MST slot allocation, MSO, DSC, metadata, and ALPM transitions. Status, pending, and deadline fields imply external polling or acknowledgement loops.
3. `UNIPHY[A-F]` and `DCIO_*` fields are used when selecting physical link routing, applying resets or timing delays, and enabling link output after crossbar and per-channel settings are ready.
4. `LVTMA_PWRSEQ_*` and `BL_PWM_*` fields participate in panel power and backlight sequencing, including target state, current state, done status, reference dividers, delays, and PWM duty/period programming.

Any legal value checks, lock/update ordering, write-one-to-clear behavior, waits, retries, or register side-effect handling are implemented by driver code and hardware documentation outside this chunk.

## State And Data Semantics

The macros describe packed fields in 32-bit MMIO registers. They are immutable C preprocessor constants; mutable state is the underlying DCN hardware register file.

Common state patterns visible in the line range:

- One-bit control/status fields: enable, reset, lock, disable, override, polarity, pending, taken, clear, acknowledged, active, done, and interrupt/status flags.
- Packed numeric fields: line numbers, timing totals/start/sync/size values, audio N/M and CTS values, byte payload fields, CRC values, packet periods, MST slot counts, DSC slice width and bytes-per-pixel, power-sequence delays, PHY delay settings, lane stagger delay, and backlight PWM active count.
- Repeated packet state: `VPG5_VPG_GSP_FRAME_UPDATE_CTRL`, `VPG5_VPG_GSP_IMMEDIATE_UPDATE_CTRL`, `DP[4-5]_DP_SEC_CNTL2` through `7`, `DP[4-5]_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DIG5_HDMI_GENERIC_PACKET_CONTROL*` expose send, pending, line selection, any-line, continuous-send, and deadline/status bits across packet indices.
- Repeated hardware instances: `DIG5`, `DP5`, and `UNIPHY[A-F]` mirror fields seen in sibling instance blocks elsewhere in the same generated file, so generated parity across instances is part of the implicit contract.
- Handshake and double-buffer fields appear in `DP[4-5]_DP_DB_CNTL`, `DP[4-5]_DP_GSP_EN_DB_STATUS`, `DIG5_HDMI_DB_CONTROL`, VPG update controls, LVTMA status, and the partial PWM block; these should be treated as hardware state machines, not simple memory variables.

## Dependencies And Integration

This chunk depends on the companion generated DCN 3.0 register-address header for the actual MMIO offsets. This file provides only field masks and shifts; register addresses, base indices, register lists, and access wrappers are outside the requested range.

Observed include sites for `dcn_3_0_0_sh_mask.h` include DCN30/DCN302 DMUB, IRQ service, clock manager, GPIO, hardware translation/factory, and resource code under `sources/linux/drivers/gpu/drm/amd/display/`. Those consumers typically combine these macros with AMD display helper macros such as register read/write, field update, and field get operations.

The naming convention is the integration contract:

- A register address macro such as `mmDP5_DP_LINK_CNTL` or `mmDIG5_HDMI_CONTROL` comes from an offset/header table outside this chunk.
- A field name such as `DP_LINK_RATE` or `HDMI_PACKET_GEN_VERSION` is paired with `__SHIFT` and `_MASK` constants from this file.
- Driver code performs the actual read-modify-write, polling, acknowledgement, or table initialization.

The visible address-block comments also tie the groups to hardware regions: `dce_dc_dio_dig5_vpg_vpg_dispdec`, `dce_dc_dio_dig5_afmt_afmt_dispdec`, `dce_dc_dio_dig5_dme_dme_dispdec`, `dce_dc_dio_dig5_dispdec`, `dce_dc_dio_dp5_dispdec`, and `dce_dc_dcio_dcio_dispdec`.

## Risks

- Incorrect shift or mask constants compile cleanly but can program the wrong hardware bits, causing display link failures, packet corruption, audio/metadata issues, PHY routing errors, panel power sequencing failures, or broken backlight behavior.
- This range starts after earlier `DP4` definitions and ends inside `BL_PWM_CNTL`. Treating the chunk boundaries as register-family boundaries would miss required context and produce an incomplete register map.
- Many visible fields are handshake-like (`*_PENDING`, `*_TAKEN`, `*_TAKEN_CLR`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, `*_DEADLINE_MISSED`, `*_STATUS`, `*_DONE`). Consumers must preserve the hardware-defined semantics for reads, writes, clears, and polling.
- DisplayPort fields span protocol-sensitive areas such as link training, MST/MSE, MSO, DSC, secondary packets, metadata, and ALPM. The masks do not encode legal values or sequencing constraints.
- HDMI/AFMT/VPG packet fields expose many byte lanes and per-packet controls. A field-width or line-number mismatch can silently produce malformed infoframes or stale packet updates.
- Repeated instance blocks are vulnerable to generator drift. `DIG5`/`DP5` should align with sibling `DIG0-4`/`DP0-4` and any following instances; `UNIPHYA-F` should remain mechanically identical except for the instance prefix.
- High-bit masks such as `0x80000000L` use an `L` suffix. Linux builds normally handle these constants as intended, but downstream arithmetic should avoid relying on signed interpretation.

## Unresolved Cross-Chunk References

- The chunk begins at `DP4_DP_MSO_CNTL1`; earlier `DP4` link, DPHY, stream, MSA, MSE, and `DP4_DP_MSO_CNTL` definitions are before line 46834 and are required for a complete DP4 register-family report.
- `BL_PWM_CNTL` is incomplete in this chunk. Its remaining shifts and masks, plus `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, and later DCIO/GSL/soft-reset or GPIO-related fields, continue after line 49228.
- Companion register address definitions, base indices, and generated register lists are outside this `*_sh_mask.h` slice, so this chunk alone cannot map fields to numeric MMIO addresses.
- Runtime users and sequencing code are outside the range. The report can identify likely consumers and hardware flows from names, but cannot prove exact ordering or side-effect rules without driver code or hardware documentation.
- Cross-instance consistency for `DIG5`, `DP5`, and `UNIPHY[A-F]` requires comparison with neighboring chunks that define sibling instances and with generated headers from adjacent DCN generations.
