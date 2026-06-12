# Chunk Research: chunk_056dbc424f2c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`
Line range: 4184-8158

## Scope

This chunk is a generated-style AMD DCE 8.0 register bitfield mask/shift section. It contains only C preprocessor `#define` constants; there are no functions, structs, enums, include directives, local variables, or executable statements in this range.

The range starts inside `DVO_VREF_CONTROL`: line 4184 provides only `DVO_VREFCAL__SHIFT`, while the matching `DVO_VREFCAL_MASK` and earlier VREF fields are on lines 4179-4183. The range ends inside `SLAVE_COMM_DATA_REG1`: only byte 0 and byte 1 fields are visible on lines 8155-8158, with byte 2 and byte 3 fields continuing after the chunk.

The visible slice contains 3,975 `#define` lines: 1,987 mask macros, 1,988 shift macros, and 533 distinct register-name prefixes.

## APIs And Macro Surface

The public API exported by this chunk is the AMD register-header bitfield convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Driver code includes this header alongside companion register-offset headers and uses these constants to compose read-modify-write operations against memory-mapped display registers. Typical consumers clear a field with `~FIELD_MASK` and encode a new value with `value << FIELD__SHIFT`.

Major register families visible in this chunk:

- DVO, UNIPHY, DAC, and I2S/SPDIF GPIO field definitions at the start of the slice, covering output PHY test patterns, skew, TX emphasis/voltage swing, PLL setup, power control, synchronization, BIST/test output, lane inversion, and channel crossbar fields.
- DCP primary graphics plane fields: `GRPH_*` enable/control, tiling, format, surface addresses, pitch, viewport extents, update lock/pending state, page-flip interrupts, display fetch queue, compression, stereo flip, XDMA recovery and underflow monitoring, and hardware rotation.
- Overlay plane fields: `OVL_*` enable/control, tiling, surface addresses, pitch, source/destination extents, update locking, DFQ state, secondary surface and stereo flip, plus overlay scaler edge-pixel controls.
- Color pipeline fields: input gamma, prescale, input CSC, output CSC, common transform matrices, denorm, output round/clamp, key ranges, degamma, gamut remap, spatial dither, LUT programming, regamma LUT/region controls, and alpha blending.
- Cursor fields for both `CUR_*` and `CUR2_*`: enable/mode, surface address, size, position, hot spot, colors, update locking, stereo offsets, and request filtering.
- Digital front-end/back-end and encoder fields: `DIG_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, `LVDS_*`, and `DOUT_*` macros for source selection, CRC, test patterns, FIFO state, HDMI packets, audio format infoframes, ACR values, IEC 60958 channel status, TMDS control patterns, LVDS data formatting, lane enables, scratch registers, and DCE/VCE routing.
- Hotplug and display I2C fields: `DC_HPD1` through `DC_HPD6`, fast-train and toggle-filter controls, `DC_I2C_*` hardware/software transaction fields for DDC1-DDC6 and DDCVGA, and `GENERIC_I2C_*` control/status/transaction/pin-selection fields.
- Interrupt fabric and microcontroller fields: `DISP_INTERRUPT_STATUS*` continuation registers, display timer controls, AUX debug registers, `DMCU_*` control/status/RAM/firmware/interrupt routing fields, host/uC interrupt masks, scratch, interrupt counters, firmware checksum byte positions, uC clock gating, and master/slave communication registers.

## Control Flow

There is no direct software control flow in this chunk. The control-flow effect is indirect through hardware programming sequences in AMDGPU display code.

Several field groups imply hardware state-machine sequencing:

- `GRPH_UPDATE`, `OVL_UPDATE`, `CUR_UPDATE`, and `CUR2_UPDATE` expose pending/taken bits, update locks, stereo update modes, and multiple-update suppression. Callers must sequence surface or mode updates around these lock/pending semantics.
- `GRPH_FLIP_CONTROL`, `GRPH_STEREOSYNC_FLIP`, `OVL_STEREOSYNC_FLIP`, `DCP_GSL_CONTROL`, and flip-rate fields control page-flip timing and synchronization across display pipes.
- `DC_I2C_CONTROL`, `DC_I2C_TRANSACTION0` through `TRANSACTION3`, `DC_I2C_DATA`, and the generic I2C equivalents model transaction programs: start/stop bits, read/write direction, stop-on-NACK behavior, byte counts, data indexes, go/reset/enables, done/abort/timeout status, and interrupt acknowledgement.
- `DC_HPDn_INT_STATUS`, `DC_HPDn_INT_CONTROL`, and `DC_HPDn_CONTROL` model hotplug sense, delayed sense, RX interrupt status, acknowledgement, polarity, enable, timers, and debounce/filter controls.
- `DISP_INTERRUPT_STATUS` and continuation registers form a chained interrupt-status surface. High-bit continuation fields indicate that additional status registers must be inspected for the full interrupt set.
- `DMCU_CTRL`, RAM access controls, firmware address/checksum fields, event trigger, internal interrupt status, and host/uC interrupt routing fields support DMCU firmware boot, mailbox-like communication, and interrupt delivery sequences.

## State Modeled By The Macros

The chunk models hardware state rather than software-owned data structures.

Important state categories include:

- Display output PHY state: UNIPHY transmitter pre-emphasis, voltage swing, PLL dividers/reference selection/spread spectrum, power/reset, link enable, channel inversion/crossbar, BIST/test pattern output, and DVO skew/VREF.
- Audio/video GPIO state: I2S/SPDIF mask, output value, enable, input/readback, and drive-strength fields.
- Plane memory state: graphics and overlay surface base addresses, high address bits, pitch, offsets, extents, tiling parameters, bank/pipe configuration, endian/color crossbar swizzle, compression surface address/pitch, and in-use address readback.
- Color and composition state: CSC matrix coefficients, prescale bias/scale values, clamp bounds, key ranges, degamma/regamma/gamut modes, LUT indexes/data/write masks, dither seeds, alpha and cursor blending.
- Cursor state: primary and secondary cursor image addresses, size, position, hot spot, colors, stereo offsets, update locks, urgent/force-memory-controller controls, and magnification.
- Encoder packet/audio state: HDMI/AFMT packet send/continue/update/line controls, generic packet bytes, AVI/MPEG/audio infoframes, ACR CTS/N values and status, audio CRC/ramp/test controls, IEC 60958 status fields, audio FIFO status, and source selection.
- Link and connector state: DIG source selection, stereo gating, dual-link enable, TMDS/LVDS formatting, lane enables, HPD sense/interrupt state, AUX debug data, I2C arbitration, EDID detect, and fast-training delays.
- Global display interrupt state: per-pipe mode-change, underflow, vline/vblank, CRTC trigger/snapshot, DP fast training, stream disable, HPD/RX, AUX done, I2C done, DMCU, ABM, timing sync, vertical interrupt, performance monitor, and continuation bits.
- DMCU state: uC enable/reset/status, firmware and RAM access windows, firmware checksum sampling, DMCU/DCPG/vblank interrupt occurrence/clear/mask/routing, scratch and communication registers.

## Dependencies

This chunk is useful only with surrounding generated AMD display headers and driver register-access helpers:

- Register address macros for these fields are defined in companion DCE 8.0 register offset headers, not in this line range.
- Callers depend on AMDGPU register access helpers and generated macro utilities elsewhere in the driver tree to read/write MMIO registers.
- Adjacent chunks are needed for complete register records at both boundaries: `DVO_VREF_CONTROL` begins before line 4184, and `SLAVE_COMM_DATA_REG1` continues after line 8158.
- Semantic meanings for encoded values are mostly not present here. For example, the numeric encodings for color modes, array modes, PLL reference sources, HPD timing values, I2C status codes, audio packet modes, and interrupt routing selections require hardware documentation or higher-level driver code.
- Sibling ASIC-version headers provide similar macro names with generation-specific masks and field availability. Code must include the DCE version matching the active ASIC.

## Risks And Invariants

- Manual edits are high risk. A one-bit mask or shift error can silently corrupt display hardware programming, causing scanout corruption, bad color conversion, broken hotplug, failed I2C/EDID transactions, bad audio packets, missed interrupts, or DMCU communication failures.
- Boundary splits are significant. This chunk is not a syntactically or semantically complete register section because it starts and ends in the middle of register field groups.
- Many fields use high-bit masks such as `0x80000000`. Downstream code should operate on unsigned register values and avoid signedness-sensitive arithmetic.
- Several macros intentionally include repeated `MASK` words, such as interrupt mask fields named `*_MASK_MASK`. These are part of the generated API and should not be normalized.
- Repeated per-instance definitions must remain aligned across HPD1-HPD6, DDC1-DDC6, AUX1-AUX6, CRTC/display-pipe continuation registers, and DMCU DCFE/vblank interrupt fields. Copying fields across instances without preserving suffixes would misroute hardware operations.
- Enable/value and status/ack/clear pairs require careful use. Acknowledgement or clear fields often share the same bit position as occurrence/status fields, and override-style fields are inert or dangerous depending on their matching enable bits.
- Field widths do not validate caller input. Callers must mask or range-check values before shifting into fields such as addresses, LUT indexes, matrix coefficients, timers, packet bytes, I2C counts, and interrupt masks.

## Unresolved Cross-Chunk References

- Lines 4179-4183 before this chunk define the missing `DVO_VREF_CONTROL` mask and earlier VREF fields for the register that is partially visible at line 4184.
- Lines 8159-8162 after this chunk complete `SLAVE_COMM_DATA_REG1`, and subsequent lines continue with `SLAVE_COMM_DATA_REG2`, `SLAVE_COMM_DATA_REG3`, and related communication fields.
- Register offset definitions, block instancing rules, and MMIO access helpers are outside this chunk.
- The higher-level display code that consumes these masks for plane programming, color management, hotplug, I2C/DDC, HDMI audio/infoframes, interrupt handling, and DMCU firmware/mailbox sequencing is outside this source range.
- Hardware reset defaults, legal enum values, and ordering requirements for multi-register programming sequences are not visible in this generated mask/shift slice.
