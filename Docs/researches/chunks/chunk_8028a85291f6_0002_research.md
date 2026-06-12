# Chunk Research: chunk_8028a85291f6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_sh_mask.h`
Line range: 4040-7908

## Scope

This chunk is a generated-style AMD DCE 11.2 register field header. It contains C preprocessor constants only: every visible entry is a `#define` for a register field mask or its corresponding bit shift. There are no functions, structs, inline helpers, or executable statements in this line range.

The range starts mid-register at `DC_GPIO_DDC2_MASK` and continues through display GPIO, AUX/HPD pad controls, reserved PHY/macro windows, graphics plane and display color pipeline fields, HDMI/AFMT/TMDS digital encoder fields, and DMCU microcontroller fields. The range ends inside `DMCU_INTERRUPT_STATUS`, so both the first and last register groups are cross-chunk fragments.

## APIs and Register Field Surface

- GPIO DDC/AUX pads: `DC_GPIO_DDC2_*` through `DC_GPIO_DDC6_*`, plus `DC_GPIO_DDCVGA_*`, define mask, output value (`_A`), output enable (`_EN`), and sampled value (`_Y`) fields for DDC clock/data lines. These include AUX pad mode, AUX polarity, pull-down enable, receive status, and per-line drive strength fields.
- Analog/sync/genlock GPIOs: `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, and `DC_GPIO_PWRSEQ_*` define HSYNC/VSYNC, genlock clock/vsync, swaplock, backlight/panel-power, and external sync input fields. The fields cover mask bits, pull-down or pull-up control, receive status, muxing to CRTC sync sources, output enable, and sampled values.
- Hotplug detect pads: `DC_GPIO_HPD_*`, `DC_GPIO_HPD_CTRL_0`, and `DC_GPIO_HPD_CTRL_1` define HPD1-HPD6 mask/status/enable/value fields and pad electrical controls such as Schmitt enable, slew, fall slew select, spike filter enable/select, CSEL/RSEL, and bias controls.
- Pad strength and miscellaneous GPIO pad controls: `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`, `DVO_VREF_CONTROL`, `DVO_SKEW_ADJUST`, `DC_GPIO_RECEIVER_EN0`, `DC_GPIO_RECEIVER_EN1`, `DC_GPIO_I2S_SPDIF_*`, `DC_GPIO_TX12_EN`, and `DC_GPIO_AUX_CTRL_0/1/2` expose electrical tuning for AUX, HPD, I2C, DVO, I2S/SPDIF, transmitter, and receiver paths.
- Reserved macro windows: `DAC_MACRO_CNTL_RESERVED0-3`, `UNIPHY_MACRO_CNTL_RESERVED0-159`, `DCRX_PHY_MACRO_CNTL_RESERVED0-379`, and `DPHY_MACRO_CNTL_RESERVED0-63` all expose full-register `0xffffffff` masks with shift zero for reserved control words.
- Graphics/DCP plane registers: `GRPH_ENABLE`, `GRPH_CONTROL`, surface address/pitch/offset/window fields, update and flip controls, DFQ status/control, pflip interrupt status/control, prescale, input/output CSC matrices, clamp/denorm/keying, degamma/gamut remap, spatial dithering, cursor state, LUT access/control, CRC, DVMM PTE, GSL, stereo flip, rotation, XDMA underflow detection, and surface counters.
- Regamma fields: `REGAMMA_CONTROL`, LUT index/data/write-enable, and A/B piecewise region controls define start, slope, end, end base, LUT offsets, and segment counts for regions 0-15.
- Digital encoder and HDMI/AFMT/TMDS fields: `DIG_FE_CNTL`, output CRC, test/random patterns, FIFO and DISPCLK switch status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet fields, AFMT audio/isrc/info/audio CRC/ramp/status controls, backend controls, TMDS control characters, stereo sync, debug, DC balancer, CTL generator, DIG version/lane enable, and DIG test debug index/data.
- DMCU fields: `DMCU_CTRL`, `DMCU_STATUS`, firmware/PC address and checksum registers, RAM access controls for ERAM/IRAM, event trigger, internal interrupt status, static-screen interrupt status/clear bits, and the visible part of host `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no local control flow. The header contributes symbolic constants that downstream driver code uses in register read/modify/write sequences, usually by combining a field mask and shift to pack or extract bitfields.

The only implicit "flow" is naming convention:

1. A hardware register is represented by one or more `REGISTER__FIELD_MASK` constants.
2. The same field normally has a matching `REGISTER__FIELD__SHIFT` constant.
3. Driver code outside this file can clear a field with the mask, shift a value by the shift constant, and apply it to MMIO register values.

The chunk therefore has no branch conditions, loops, locking, error paths, or initialization order of its own. All sequencing requirements live in the consumers that program the display engine, GPIO pads, encoder, audio formatter, or DMCU.

## State and Side Effects

This chunk defines compile-time preprocessor state only. It does not allocate storage, mutate data, perform MMIO, or directly affect hardware at runtime.

The represented hardware state is broad:

- GPIO/DDC/HPD/sync/power sequencing pin state, pad enables, pull controls, receiver status, and drive strength.
- Graphics plane state including format, tiling, addresses, pitch, visible extents, update synchronization, flip behavior, DFQ/XDMA state, and pflip interrupt bits.
- Color pipeline state including prescale, CSC matrices, denorm/clamp/keying, degamma/gamut/regamma, LUT programming, dithering, alpha, cursor, and CRC.
- Digital encoder state including source select, lane enable, TMDS/HDMI packet generation, audio metadata, FIFO status, test patterns, and clock switching status.
- DMCU state including microcontroller reset/enable, firmware address windows, RAM host access, software/internal interrupts, static screen interrupts, and display power-related interrupt status.

Any runtime side effects arise when another compilation unit writes registers using these masks; those writes are outside this chunk.

## Dependencies

- This header depends on the surrounding generated register include convention for AMD DCE ASICs: field names must match register offset definitions in adjacent headers and table-driven driver code.
- Consumers likely include AMDGPU/DC display code that uses helpers/macros for register field packing and MMIO access. Those helpers are not visible here.
- The constants must match the DCE 11.2 hardware register specification. The header itself provides no validation that masks are contiguous, shifts match masks, or fields are legal for a given ASIC revision.
- The `*_MASK` and `*__SHIFT` pairs depend on C preprocessor textual inclusion. Name collisions, include order, and architecture-specific register-map selection are managed outside this chunk.

## Risks and Edge Cases

- Because this is generated bitfield data, a single incorrect mask or shift can silently program the wrong hardware bits. The compiler cannot detect semantic mismatches between a mask and its shift.
- The line range begins inside `DC_GPIO_DDC2_MASK`; earlier DDC2 fields are not visible here, so any assessment of that register's full layout is incomplete in this chunk.
- The line range ends inside `DMCU_INTERRUPT_STATUS`; later interrupt fields, if any, are outside this report.
- Several interrupt/status registers define occurred and clear fields on the same bit positions, for example static-screen and DMCU interrupt fields. Consumers must use the proper read/write semantics for status versus write-one-to-clear behavior.
- Reserved macro control fields expose full `0xffffffff` masks. Treating those as ordinary writable fields could be risky unless the consuming code and hardware documentation explicitly allow access.
- Address fields such as graphics primary/secondary/recovery surface addresses expose low and high portions separately. Consumers must coordinate programming order and alignment requirements outside this header.
- Pad electrical controls are repeated across DDC, AUX, HPD, I2C, I2S/SPDIF, and VGA-related registers. Cross-register consistency matters for signal integrity but is not encoded by these constants.
- Many similarly named fields differ subtly by bit position or grouping, such as HPD5/HPD6 positions, power-sequence HSYNC/VSYNC bits, and AUX/HPD pair controls. Manual use is error-prone without table-driven register access.

## Unresolved Cross-Chunk References

- The full `DC_GPIO_DDC2_MASK` definition starts before line 4040. Missing leading fields must be read from the previous chunk to reconstruct the whole DDC2 mask register.
- `DMCU_INTERRUPT_STATUS` continues after line 7908 if additional fields exist. The visible part ends at `DCPG_IHC_DCFE0_POWER_UP_INT_CLEAR`.
- Register offset definitions, register block instance mappings, and any generated enum/table data are outside this `*_sh_mask.h` chunk.
- Consumer code that interprets these constants, including register pack/unpack helpers and hardware sequencing, is outside this source file and must be reviewed separately.
- The relationship between reserved windows and real hardware access policy is not resolvable from this chunk alone.
