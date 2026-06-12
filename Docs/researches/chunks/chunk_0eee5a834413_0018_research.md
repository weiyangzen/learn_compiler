# Chunk Research: chunk_0eee5a834413_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 42025-44412

## Scope

This chunk is a generated DCN 2.1.0 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable code. The requested range starts inside the `DIG4_AFMT_60958_1` bitfield definitions and ends after `DSCC0_DSCC_STATUS` in the first DSC0 compressor block.

The visible content is organized as comment-delimited register groups followed by paired `__SHIFT` and `_MASK` macros. Within this range there are 2,180 visible `#define` lines: 1,089 shift definitions and 1,091 mask definitions. The two-extra mask count is caused by the chunk boundaries starting and ending in the middle of larger generated register sections rather than on complete logical block boundaries.

## APIs And Data Defined

The chunk exports preprocessor macros with the generated hardware naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field, usually with an `L` integer suffix.

The first visible region completes and extends the `DIG4` digital encoder surface. It includes AFMT audio channel status and audio test/CRC controls, audio status and packet-control fields, VBI/generic packet fields, infoframe update fields, digital backend routing and enable fields, TMDS control-character generation, TMDS DC balancing, TMDS feedback/stereosync, lane enable, and generic HDMI packet control fields. The chunk starts after the beginning of `DIG4_AFMT_60958_1`, so the complete register group is only recoverable with the prior chunk.

The next major address block is `dce_dc_dio_dp4_dispdec`. `DP4_*` groups define DisplayPort link control, pixel format, MSA colorimetry and timing, video stream control, steering FIFO fields, DPHY training/symbol/scrambler/CRC controls, secondary packet/audio/timestamp controls, MST/MSE slot allocation and timing, MSO and DSC controls, secondary packet metadata, double-buffering, VBID misc fields, DSC bytes-per-pixel, and ALPM fields.

The following `dce_dc_dcio_dcio_dispdec` block covers DCIO-level configuration. It defines generic DC registers, reference-clock control, UNIPHY A-E link and channel crossbar controls, write-command delay, pinstraps, embedded-panel power sequencing, backlight PWM, GSL/genlock/swaplock pad controls, DCIO clock control, and DCIO soft-reset fields.

The `dce_dc_dcio_dcio_chip_dispdec` block defines GPIO and pad-control masks for display pins. It includes generic GPIO A/B/C/D/E/F/G fields, DDC1-DDC5 and DDCVGA data/clock fields, genlock/swaplock fields, HPD1-HPD6 masks/enables/readback, power-sequencing pins, pad strengths, AUX PHY control, TX/RX enable, pullup enable, AUX control registers, DDC I2C pad mode and voltage-control bits, and per-AUX power-good bits.

The final visible portion starts the DSC0 register families: `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*`. It defines DSC clock/debug controls, DSCC input-interface underflow/status/pixel-format fields, picture width/height fields, DSCC slice/ICH configuration, rate-control buffer model size, disable-ICH, and double-buffer update-pending status.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants that become meaningful only when included by AMD display driver source and expanded through register helper macros.

The indirect consumer flow is:

1. A DCN21 display component includes `dcn_2_1_0_sh_mask.h` plus the matching offset header.
2. A register-list or field-list macro expands the generated names into C struct initializers or register helper calls.
3. Runtime code uses those struct fields with helper APIs such as `REG_READ`, `REG_WRITE`, `REG_SET`, `REG_UPDATE`, and `REG_GET`.
4. The helper composes or extracts memory-mapped hardware register values using the masks and shifts defined here.

For example, DCN21 resource code populates DSC shift/mask tables through `DSC_REG_LIST_SH_MASK_DCN20(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN20(_MASK)`, which consume `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` names visible at the end of this chunk. DCN21 GPIO code includes this header and uses `DC_GPIO_*` masks to translate GPIO IDs to offsets and masks. DCN21 DMUB and IRQ code also include the same generated header, though the specific fields they consume may live in other chunks of this file.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. Their state effect is entirely through downstream register access.

The constants describe hardware state fields for:

- DIG4 HDMI/TMDS/audio packet generation, packet update, CRC/status acknowledgement, backend source selection, lane enable, and force-disable control.
- DP4 link bring-up and video stream state, including DPHY training, CRC readback, scrambling, secondary packets, MST/MSE allocation, DSC transport, metadata, VBID, ALPM, and double-buffer status.
- DCIO clock, pinstrap, UNIPHY routing, soft reset, backlight PWM, panel power sequence, and external synchronization pads.
- GPIO/DDC/HPD/AUX pad state, including input/output enables, readback, pullups, AUX termination, DDC I2C mode, pad voltage controls, and AUX/I2C power-good status.
- DSC0 compressor and compressor-interface configuration, including input format, component depth, dimensions, slice layout, ICH behavior, buffer model size, and update-pending status.

Incorrect constants would not fail locally in this header. They would cause downstream code to set, clear, acknowledge, or poll the wrong hardware bits, potentially affecting display link training, audio metadata, HDMI/DP packet delivery, HPD/DDC/AUX pin behavior, embedded-panel sequencing, backlight PWM, DSC enablement, or underrun/error status handling.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard and file-level generation context are outside the requested range.
- Register address macros are in matching DCN offset headers, while this file provides only shift and mask values.
- AMD display code expects exact generated macro spelling. Register-list macros such as `SRI`, `SR`, `DSC_SF`, `LE_SF`, `HPD_MASK_SH_LIST`, `DDC_MASK_SH_LIST`, and related helpers combine these names with offsets and struct field names.
- DCN21 resource and GPIO code include `dcn/dcn_2_1_0_sh_mask.h` directly, and DSC support reuses DCN20 DSC register-list macros whose field names match the `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` definitions visible here.
- The header is coupled to the ASIC register specification or generator that produced it. The authoritative field meanings and reset semantics are not present in this chunk.

No function, type, enum, or inline API is introduced here. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- The chunk is not syntactically or logically self-contained. It starts inside `DIG4_AFMT_60958_1` and ends immediately after `DSCC0_DSCC_STATUS`, before later DSCC interrupt/PPS fields.
- Macro names are part of a generated hardware contract. Renaming fields can break compile-time expansion in resource, GPIO, DSC, DIO, DMUB, or IRQ code.
- Mask and shift consistency is the core invariant. Each field mask must align with its shift and width; this generated header performs no self-checking.
- Repeated instance blocks are easy to corrupt mechanically. `DIG4`/`DP4` mirror other DIG/DP instances elsewhere in the file, while GPIO groups repeat similar data/clock/A/EN/Y patterns across DDC and HPD pins.
- Many fields are status, pending, clear, or acknowledgement bits. A wrong single-bit mask can acknowledge the wrong hardware event, leave an interrupt/status stuck, or hide a real error.
- Wide fields such as timing dimensions, MSA values, secondary packet line numbers, PWM periods, and DSC picture dimensions depend on exact bit widths. Truncation or shifted masks could produce valid-looking but wrong display programming.
- The DCIO/GPIO/AUX pad controls are board- and PHY-sensitive. Incorrect values can affect physical link behavior, DDC/AUX communication, HPD detection, panel power sequencing, or pad electrical settings.
- Cross-generation reuse is risky. Similar macro names appear in DCN 2.0, 3.x, DPCS, and later headers, but values may differ by ASIC generation.

## Unresolved Cross-Chunk References

- Lines before 42025 contain the start of `DIG4_AFMT_60958_1`, including earlier fields in that register group.
- Lines after 44412 continue the DSCC0 block with interrupt/status, PPS configuration, memory power, debug/error, rate-buffer, and DSCRM-related DSC fields.
- The complete generated header prologue, include guard, and earlier DIG4/HDMI register families are outside this range.
- The matching DCN 2.1.0 offset definitions are outside this chunk and are required to turn these field masks into memory-mapped register addresses.
- Runtime consumers that give these constants behavior are outside this header, including DCN21 resource tables, DCN21 GPIO translation/factory code, DIO/link encoder helpers, DMUB support, IRQ service, and DSC programming code.
- The hardware register database or generator that proves the bit positions and masks is not visible in the repository slice examined here.
