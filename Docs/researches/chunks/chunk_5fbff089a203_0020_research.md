# Chunk Research: chunk_5fbff089a203_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 46995-49404

## Scope

This chunk is a generated AMD DCN 2.0 register mask/shift header slice. It contains only preprocessor macro definitions for hardware register bitfields, in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, executable statements, or local include directives in this range.

The range covers 2,174 macro definitions across 227 visible register groups. It begins inside `addressBlock: dce_dc_dio_dig5_dispdec` at `DIG5_DIG_OUTPUT_CRC_CNTL`, continues through the `DIG5` HDMI/AFMT/TMDS/DIG back-end controls, then covers `addressBlock: dce_dc_dio_dp5_dispdec`, `addressBlock: dce_dc_dcio_dcio_dispdec`, and the start of `addressBlock: dce_dc_dcio_dcio_chip_dispdec`. The chunk ends inside the `DC_GPIO_HPD_EN` register block.

## APIs And Exports

The exported API surface is compile-time constants for DCN 2.0 display hardware fields. Downstream code combines these masks and shifts with companion register-address macros and MMIO helper functions.

Major macro families in this chunk:

- `DIG5_*`: display interface generator instance 5 fields for output CRC, clock/test/random patterns, FIFO status, HDMI metadata/generic packets, HDMI control/status, HDMI audio clock regeneration, VBI/infoframe packets, AFMT ISRC/MPEG/generic payload bytes, audio info/channel status, audio CRC/ramp/status controls, DIG back-end enable/control, TMDS control characters/sync patterns/DC balancing, DIG version/lane enable, AFMT clock control, generic packet update/pending status, and forced DIG disable.
- `DP5_*`: DisplayPort instance 5 fields for link training/status, pixel format, MSA colorimetry/misc/VBID timing, stream enable/disable interrupts, steer FIFO and overflow acknowledgement, DPHY control/training/PRBS/scrambler/CRC/FEC/fast training, secondary-data-packet enable/framing/audio timing/generic packet send controls, MST/MSE rate and slot-allocation tables, MSO controls, DSC mode/bytes-per-pixel, metadata transmission, and ALPM sleep/standby signaling.
- `DC_GENERICA`, `DC_GENERICB`, and `DC_REF_CLK_CNTL`: generic DCIO clock/reference-output selection fields.
- `UNIPHY[A-F]_*`: repeated PHY link-control and channel-crossbar definitions for six UNIPHY instances. Each link block exports pixel-valid reset, channel inversion, lane staggering, HPD-gated link enable, channel source selection, and link-enable fields.
- `DCIO_*`, `DC_PINSTRAPS`, `LVTMA_*`, and `BL_PWM_*`: write-command delay, pinstrap, panel power sequencing, backlight PWM, GSL genlock/swaplock pad, clock gate/test-clock, and soft-reset fields.
- `DC_GPIO_*`: generic GPIO, DDC/AUX pads 1 through 6 plus VGA DDC, genlock/swaplock GPIO, and the start of HPD GPIO controls. These include mask, pull, receive, AUX mode/polarity, hardware pull-down enable, drive-strength, A/value, EN/output-enable, and Y/readback fields.

## Control Flow

There is no C control flow in this chunk. The only ordering is the generated register declaration order, grouped by comments naming registers and address blocks.

The hardware sequencing implied by the fields is important for consumers outside this header:

- DIG5/HDMI/AFMT consumers typically configure clocks, lane enable, packet payloads, packet send modes, and update/pending bits before or during stream enable.
- DP5 consumers perform link setup, DPHY training, stream enable, M/N timing, MSA/VBID programming, secondary packet scheduling, MST/MSO slot programming, DSC configuration, metadata transmission, and ALPM transitions through separate control/status fields.
- DCIO/UNIPHY consumers select clocks and lane routing, assert or release soft resets, and enable links after programming crossbar and PHY controls.
- Panel/backlight consumers coordinate LVTMA power-state transitions, delay registers, PWM period/duty registers, and lock/update-pending fields.
- GPIO consumers manipulate separate mask/configuration, output value (`*_A`), output enable (`*_EN`), and input/readback (`*_Y`) registers for DDC, HPD, generic GPIO, and genlock/swaplock pins.

Any polling, acknowledgement, write-one-to-clear behavior, lock/unlock ordering, or retry logic is implemented by external driver code; this chunk only supplies bit positions.

## State And Data Semantics

The macros describe packed bit state in 32-bit hardware registers. Common semantics visible in this range:

- Single-bit controls and statuses are represented by one-bit masks, including enable, pending, status, ack, mask, reset, lock, bypass, override, and polarity fields.
- Multi-bit fields encode packed values such as line numbers, link lane counts, pixel encoding/depth, M/N dividers, MSA bytes, CRC values, DP MST slots, MSO secondary-packet enables, DSC slice width/bytes-per-pixel, power-sequence delays, PWM period/duty, and GPIO receive/drive-strength fields.
- Repeated packet fields appear in compact arrays: HDMI generic packets 0-7, AFMT generic bytes 0-7, DP secondary GSP packets 0-7, and their line/send/pending/deadline/status controls.
- Repeated hardware-instance fields follow predictable prefixes: `DIG5` and `DP5` are instance-specific DIO blocks, while `UNIPHYA` through `UNIPHYF` share identical link/crossbar layouts.
- GPIO blocks use a consistent split: `*_MASK` configures masking, pull state, receive mode, AUX mode/polarity, and drive strength; `*_A` provides output value; `*_EN` controls output enable and pad options; `*_Y` exposes readback/input state.
- Some fields are explicitly status or handshake-related, such as FIFO errors, HDMI/AFMT/DP packet pending flags, DPHY CRC valid/phase error, fast-training completion, DP DB pending/taken, LVTMA power sequence done, PWM update pending, and HPD receive fields.

No mutable software state is declared here. The mutable state is the underlying DCN 2.0 hardware register file that these masks describe.

## Dependencies And Integration

This header depends conceptually on companion generated register-address headers in the AMDGPU DCN include tree. This chunk supplies only bit shifts and masks; actual MMIO offsets, register lists, and helper accessors are outside this line range.

Integration is through AMD display driver register helpers that use the generated naming convention:

- Register address macros identify the MMIO register.
- `__SHIFT` and `_MASK` macros from this file encode or decode fields.
- Driver code performs read-modify-write, polling, acknowledgement, and table initialization.

The naming and structure mirror other DIO/DCIO instances in this same file. `DIG5` and `DP5` likely align with preceding `DIG0`-`DIG4`/`DP0`-`DP4` chunks and possibly following chip GPIO chunks, so generator consistency across instances is part of the implicit contract.

## Risks

- Incorrect masks or shifts compile cleanly but can silently program the wrong hardware bit, causing display link, audio packet, hotplug, GPIO, backlight, or panel power failures.
- The repeated instance blocks are vulnerable to generator drift. `UNIPHYA-F`, DDC1-6, and packet 0-7 fields should be compared mechanically against their sibling instances when validating the full file.
- Several fields are handshake or interrupt-related (`*_PENDING`, `*_ACK`, `*_MASK`, `*_STATUS`, `*_TAKEN_CLR`). Misinterpreting these as ordinary read/write data can leave packets stuck, fail to clear events, or mask interrupts.
- DisplayPort link training, FEC, DSC, MST/MSO, metadata, and ALPM fields have external protocol constraints not encoded by these macros. Consumers must enforce legal values and sequencing.
- GPIO/DDC/AUX/HPD fields affect physical pads. Wrong pull, polarity, drive-strength, AUX mode, or output-enable settings can break monitor detection or DDC/AUX transactions.
- `MASK` constants use an `L` suffix. Linux-supported targets normally handle these values as intended, but consumers should avoid signed arithmetic assumptions, especially for high-bit masks such as `0x80000000L`.
- This chunk ends mid-register, so a report or generated table that treats `DC_GPIO_HPD_EN` as complete from this slice alone will miss later HPD enable masks.

## Unresolved Cross-Chunk References

- The chunk starts after the `DIG5_DIG_FE_CNTL` block and its `addressBlock: dce_dc_dio_dig5_dispdec` comment, which are visible immediately before line 46995 but outside the requested range.
- The DIG5 block is a continuation of earlier DIG instance patterns. Other chunks are needed to confirm parity with `DIG0`-`DIG4` and any register-address definitions for DIG5.
- The DP5 block begins in this chunk, but companion DP5 register offsets and runtime users are outside the range. Other DP instance chunks are needed to compare generated field consistency.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec` begins here, but the GPIO chip block continues beyond line 49404. The chunk ends inside `DC_GPIO_HPD_EN`; remaining HPD enable masks, `DC_GPIO_HPD_Y`, and subsequent power-sequence GPIO definitions are in the next chunk.
- All access ordering, legal value ranges, and register side-effect semantics are unresolved in this header slice and must be inferred from AMD display driver consumers or hardware documentation.
