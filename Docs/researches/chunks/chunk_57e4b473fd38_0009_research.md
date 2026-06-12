# Chunk Research: chunk_57e4b473fd38_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 19746-22126

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It starts at the tail of `DME1_DME_MEMORY_CONTROL`, then defines most of the `DIG1` display encoder, HDMI/TMDS, `DP1` DisplayPort, DCIO/UNIPHY, panel power/backlight, and DC GPIO field macros. It ends inside `DC_GPIO_PULLUPEN`, after only the first few pull-up enable shifts.

The file content in this range is pure preprocessor data. Every visible API is a `#define` in the generated `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK` style, separated by address-block and register comments. There are no functions, structs, enums, storage definitions, or executable C statements.

## APIs And Data Defined

- The opening three lines complete `DME1_DME_MEMORY_CONTROL` masks for DME memory power disable, power state, and default low-power state. The matching register comment and shift definitions are before this chunk.
- `addressBlock: dce_dc_dio_dig1_dispdec` defines `DIG1` front-end and HDMI/TMDS display encoder fields. Major groups include `DIG1_DIG_FE_CNTL`, output CRC controls/results, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI double-buffer control, ACR CTS/N programmed and status values, AFMT audio clock, back-end enable/source/mode/HPD selection, TMDS sync/control/DC-balance/test-generation controls, DIG version, lane enables, and forced DIG disable.
- The HDMI generic packet API covers packets 0-14 across several registers. `DIG1_HDMI_GENERIC_PACKET_CONTROL0` handles send/continuous/line-reference/update-lock bits for packets 0-7; `CONTROL6` covers packets 8-14; `CONTROL5` exposes immediate-send and pending bits for packets 0-14; `CONTROL1` through `CONTROL4` and `CONTROL7` through `CONTROL10` hold per-packet line numbers and DB-pending status.
- `addressBlock: dce_dc_dio_dp1_dispdec` defines `DP1` link, stream, PHY, secondary-data-packet, MST/MSE, MSO, DSC, ALPM, and GSP fields. Major groups include link status/training, pixel format, MSA misc/timing/VBID, stream enable/defer/status/interrupt, steering FIFO overflow/ack, video M/N generation, link framing, DPHY FEC/bypass/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls and status, secondary packet enables and framing, audio M/N/readbacks, packet coding/priority/version, MSE rate/slot allocation/status, MSO secondary packet enables, DSC mode/slice width, GSP8-GSP11 line/send controls, and GSP double-buffer status.
- `addressBlock: dce_dc_dcio_dcio_dispdec` defines shared DCIO controls: generic A/B clock routing, DCIO clock gate disable, ref-clock output selection, UNIPHYA/UNIPHYB link and channel crossbar controls, write-command delays, pin strap readouts, LVTMA power sequencing and state/readback/delays, backlight PWM controls and update lock, GSL genlock/swaplock pad controls, and soft reset bits for UNIPHYA-G, DSYNCA-G, DCRXPHY, and ZCAL.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec` defines GPIO-facing register fields. It covers generic GPIO A-G mask/output-enable/output-state/readback fields; DDC1, DDC2, and DDCVGA clock/data mask, pull/powerdown, receive, AUX-pad mode/polarity, hardware powerdown, strength, A/EN/Y fields; genlock and swaplock GPIO mask/A/EN/Y fields; HPD mask, RX HPD, HPD1-6 A/EN/Y fields and Schmitt/slew/spare/select controls; power-sequence GPIO BLON/DIGON/ENA_BL mask/A/EN/Y fields; pad strength registers; `PHY_AUX_CNTL`; TX12 enable; AUX control registers 0-2; and the start of RX enable and pull-up enable maps.
- The chunk contains 2,180 `#define` lines by local count. The largest visible groups are HDMI generic packet controls, DP secondary packet/GSP controls, GPIO mask/control groups, AUX controls, and HPD/power-sequence GPIO groups.

## Control Flow

There is no local control flow. Runtime behavior is determined by DCN display driver code that includes this header and uses the constants with register access helpers.

The effective flow is external: DC driver code chooses when to program HDMI, DP, DCIO, UNIPHY, panel power, backlight, AUX/DDC, HPD, and GPIO registers. This chunk supplies compile-time bit positions and masks used to compose read/modify/write operations. Status and ack fields visible here imply polling or interrupt/ack flows outside the chunk, for example HDMI error ack/status, DIG FIFO error ack, DP stream disable ack, DP steering/TU overflow ack, DPHY CRC/fast-training status, MSE update pending, GSP send pending/deadline missed, backlight update pending, and HPD/GPIO receive states.

## State And Data Effects

- The macros define no software storage and mutate no state by themselves.
- When consumed by register helpers, the constants affect hardware state for display link setup, packet emission, audio timing metadata, link training diagnostics, panel sequencing, backlight PWM, clock routing, GPIO pad modes, AUX/DDC behavior, HPD detection, and physical-layer reset/gating.
- HDMI fields can change metadata packet generation, infoframe scheduling, ACR audio clock regeneration, AVMUTE/general-control behavior, deep color/scrambling, TMDS test/control characters, and double-buffer updates.
- DP fields can change link framing, stream enable state, pixel format, M/N timing, FEC, DPHY training/test/CRC modes, secondary data packet scheduling, MST slot allocation, MSO stream setup, DSC parameters, ALPM, and generic secondary packet handling.
- DCIO/UNIPHY fields can change physical link enable, lane crossbar mapping, channel inversion, pixel-valid reset, write command delays, and block soft resets.
- GPIO/AUX/DDC/HPD fields can change pin masking, drive enable, readback routing, pull-up/pull-down and powerdown behavior, pad strength, receiver enablement, spike rejection, slew/compensation/bias settings, and HPD input interpretation.

## Dependencies

- These macros are meaningful only with matching DCN 3.0.3 register address definitions from neighboring generated ASIC register headers. This chunk does not define MMIO offsets.
- Consumers depend on AMD display register helper conventions that pair `REG_FIELD__SHIFT` and `REG_FIELD_MASK` definitions with generated register lists and helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or related bitfield macros. Those helpers and use sites are outside the requested range.
- The generated names assume the encompassing include guard and file-level include context from earlier in `dcn_3_0_3_sh_mask.h`.
- The `DIG1` and `DP1` names are instance-specific. Other DIG/DP instances are expected to appear in adjacent chunks or sibling generated headers; code that maps logical links to physical instances depends on those parallel definitions being consistent.
- The field names encode HDMI, DisplayPort, DSC, MST/MSO, AUX/DDC, HPD, panel power sequencing, and GPIO hardware concepts, but this chunk contains no protocol constants or validation logic.
- Many macros have high-bit masks such as `0x80000000L`; consumers implicitly depend on the generated `L` suffix and compiler/preprocessor treatment remaining compatible with the rest of the AMDGPU DC register infrastructure.

## Risks And Invariants

- Boundary risk: line 19746 begins mid-register. A parser or merged report must join it with the preceding `DME1_DME_MEMORY_CONTROL` shift definitions and the register comment.
- Boundary risk: line 22126 ends inside `DC_GPIO_PULLUPEN`. Only `DC_GPIO_GENERICA_PU_EN`, `GENERICB_PU_EN`, and `GENERICC_PU_EN` shifts are visible in this chunk; the remaining pull-up shifts and all masks are in the next chunk.
- Bitfield integrity is the main invariant. Each mask must match its shift and intended field width. A one-bit error can corrupt neighboring hardware fields during read/modify/write operations and may only surface as display link, audio, HPD, AUX/DDC, or panel power failures.
- Several register names naturally create double `MASK_MASK` symbols, such as fields named `*_MASK` inside `*_MASK` registers. Tooling must treat these as generated macro names, not as accidental duplication.
- Ack, pending, status, and clear fields must not be treated as ordinary retained configuration bits by consumers. Examples include HDMI DB taken clear, DP stream disable ack, FIFO error ack, MSE update pending, GSP pending/deadline missed, backlight update pending, and DPHY training/CRC status fields.
- Some fields expose physical pad tuning and reset controls. Incorrect values in `UNIPHY*_LINK_CNTL`, `DCIO_SOFT_RESET`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_*`, `DC_GPIO_HPD_EN`, and GPIO pad strength registers can break link bring-up, AUX/DDC transactions, hot-plug detection, or panel sequencing.
- The generated API is globally visible after inclusion. Mixing this DCN 3.0.3 header with incompatible ASIC address/mask headers in one translation unit would risk macro redefinition or silent use of the wrong field layout.
- This range is generated data. Manual cleanup of apparent oddities, spacing, names, or suffixes would be risky unless regenerated from the authoritative register database.

## Unresolved Cross-Chunk References

- The complete `DME1_DME_MEMORY_CONTROL` definition starts before line 19746.
- The rest of `DC_GPIO_PULLUPEN` continues after line 22126.
- Matching register address macros and instance register lists are outside this chunk, so this slice cannot map any field to an MMIO address by itself.
- Use sites that define the actual HDMI, DP, DCIO, GPIO, HPD, AUX/DDC, panel power, and backlight programming sequences are outside this header slice.
- Parallel `DIG`, `DP`, DME, GPIO, and DCIO instance definitions in neighboring chunks are needed to confirm whether all instances have identical layouts.
- Hardware reset values, legal field values, and protocol-level interpretations are not present here; they must come from the AMD register database, hardware specification, or consuming driver code.
