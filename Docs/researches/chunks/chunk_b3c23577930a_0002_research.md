# Chunk Research: chunk_b3c23577930a_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 4131-7765

## Scope

This chunk is a generated-style register field mask/shift header slice for AMD DCE 10.0 display hardware. It contains only C preprocessor `#define` constants, with no functions, structs, executable statements, includes, or conditional compilation in the visible range. The exposed "API" is the macro namespace consumed by register read/modify/write helpers elsewhere in the AMD DRM driver.

Every visible line in the requested range is a `#define`; the chunk contributes 3635 macro definitions. The usual shape is:

- `<REGISTER>__<FIELD>_MASK <hex-mask>`
- `<REGISTER>__<FIELD>__SHIFT <hex-shift>`

Consumers combine these with the matching register-address macros from adjacent generated headers, and with accessor helpers/macros outside this chunk, to compose or decode MMIO register values.

## Register Families and API Surface

The beginning of the chunk finishes PHY reserved macro-control fields:

- `UNIPHY_MACRO_CNTL_RESERVED2` through `UNIPHY_MACRO_CNTL_RESERVED31`, each exposing a full-width `UNIPHY_MACRO_CNTL_RESERVED` field with mask `0xffffffff` and shift `0`.
- `DCRX_PHY_MACRO_CNTL_RESERVED0` through `DCRX_PHY_MACRO_CNTL_RESERVED379`, each exposing a full-width `DCRX_PHY_MACRO_CNTL_RESERVED` field.
- `DPHY_MACRO_CNTL_RESERVED0` through `DPHY_MACRO_CNTL_RESERVED63`, each exposing a full-width `DPHY_MACRO_CNTL_RESERVED` field.

The DCP/graphics section defines masks and shifts for display plane and overlay programming:

- Primary graphics plane: `GRPH_ENABLE`, `GRPH_CONTROL`, `GRPH_SWAP_CNTL`, primary/secondary surface addresses, pitch, high address registers, surface offsets, start/end coordinates, update/flip controls, DFQ controls/status, interrupt status/control, compression surface address/pitch, XDMA recovery/underflow, and stereo flip state.
- Overlay plane: `OVL_ENABLE`, `OVL_CONTROL1`, `OVL_CONTROL2`, swap control, primary/secondary surface addresses, pitch, offsets, start/end coordinates, update state, DFQ state, edge-pixel control, secondary stereo flip fields, and high address fields.
- Color and scaling pipe: prescale controls/values for graphics and overlay, input/output CSC matrix registers, common matrix A/B transform registers, denorm, output rounding/clamp, color key ranges, degamma, gamut remap, spatial dither, random seeds, LUT access, and regamma LUT/region programming.
- Cursor and alpha: `CUR_CONTROL`, cursor surface address/high address, size, position, hot spot, color registers, update state, request filter, stereo control, plus `ALPHA_CONTROL`.
- Debug/test/CRC: DCP CRC control/mask/current/last, DCP debug/test index/data, line-buffer gap fields, GSL sync/update controls, `HW_ROTATION`, and `DCP_DEBUG2`.

The digital output/audio section defines masks and shifts for front-end/back-end output generation:

- DIG front end/back end: `DIG_FE_CNTL`, `DIG_OUTPUT_CRC_CNTL`, CRC result, clock/test/random patterns, FIFO status, DISPCLK switch status/control, `DIG_BE_CNTL`, `DIG_BE_EN_CNTL`, lane enable, test/debug index/data, and FE test/debug index/data.
- HDMI packetization: `HDMI_CONTROL`, `HDMI_STATUS`, audio packet control, ACR packet control/status, VBI packet control, infoframe controls, generic packet controls, and general control packet (`HDMI_GC`) fields.
- AFMT audio/infoframe data: `AFMT_AUDIO_PACKET_CONTROL2`, ISRC packet data blocks, AVI infoframe payload registers, MPEG infoframe fields, generic packet header/bytes, audio info fields, IEC 60958 channel status registers, audio CRC controls/results, ramp/test controls, status, VBI packet control, infoframe control, source select, and DTO debug control.
- TMDS/LVDS output: `TMDS_CNTL`, control characters, feedback selection, stereosync select, sync char patterns, TMDS debug controls, CTL bits, DC balancer controls, CTL0/1 and CTL2/3 generation controls, TMDS debug taps 1-13, `LVDS_DATA_CNTL`, and lane enable.

The DMCU section defines masks for the display microcontroller control plane:

- Core control/status: `DMCU_CTRL`, `DMCU_STATUS`, PC and firmware address registers, firmware checksum high/low, firmware checksum sample-byte selection, and uC clock gating/read-delay fields.
- RAM access: ERAM/IRAM host access enable bits, auto-increment controls, read/write addresses, byte enables, byte mode flags, and read/write data fields.
- Event and interrupt routing: software interrupt generation, internal interrupt code, internal-to-host trigger, internal uC interrupt status bits, static-screen interrupt status/occurred/clear bits, DMCU interrupt status, host enable masks, uC enable masks, and uC IRQ/XIRQ routing select masks.
- Communication mailbox: master/slave communication data registers split into byte fields, command registers split into byte fields, master/slave interrupt bits, and slave message-in-progress status.
- DMCU debug/test: test debug index/data and scratch register fields.

The tail of the chunk covers DMCU performance-monitor interrupt state:

- `DMCU_PERFMON_INTERRUPT_STATUS1` maps DCI, DCO, and DCCG perfmon counters 0-7 plus counter-off events to occurred/clear bits.
- `DMCU_PERFMON_INTERRUPT_STATUS2` maps DCFE0-2 perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS3` maps DCFE3-5 perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS4` maps WB and DCRX perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS5` maps DCFEV perfmon counters and its counter-off event.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` maps DCI/DCO/DCCG perfmon interrupt enable-to-uC fields.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` begins DCFE perfmon interrupt enable-to-uC fields and continues beyond this chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors the generated register table order. The operational control flow is indirect:

1. A consumer chooses a register and field macro pair.
2. The consumer shifts a field value by `<FIELD>__SHIFT`.
3. The consumer masks with `<FIELD>_MASK`.
4. The consumer writes, clears, or decodes a hardware register through external MMIO helpers.

Several interrupt-status registers intentionally reuse the same bit for `*_INT_OCCURRED` and `*_INT_CLEAR`. That suggests write-one-to-clear semantics, but the actual write behavior is owned by hardware and by consumers outside this chunk.

## State Model

This header stores no C state. It describes hardware state layout:

- Full-register reserved regions for PHY macro control blocks, mostly as opaque 32-bit fields.
- Plane state fields for graphics and overlay surfaces, including addresses, pitches, formats, tiling, stereo updates, DFQ, compression, and underflow tracking.
- Color pipeline state for CSC, gamut remap, degamma/regamma LUTs, dithering, prescale, clamps, and color-keying.
- Cursor position, image, size, hot spot, color, stereo, and update-pending state.
- Digital-output state for HDMI/AFMT/TMDS/LVDS packetization, clocking, debug, CRC, and lane control.
- DMCU firmware/RAM/mailbox/interrupt routing state.
- Perfmon interrupt pending/clear/enable state across display subblocks.

Because all values are masks and shifts, correctness depends on the generated constants matching the target ASIC register specification.

## Dependencies

Visible dependencies are entirely external:

- Register address definitions for the same DCE 10.0 registers, likely in sibling generated `*_d.h` or related ASIC register headers.
- AMD DRM register accessor helpers that understand the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention.
- Call sites in the DCE display, audio, HDMI/DP, cursor, plane, DMCU, and perfmon code that use these macros to program hardware.
- Hardware semantics for clear-on-write bits, status bits, indexed debug registers, LUT access, RAM access, and mailbox handshakes.

No local include or type dependency is introduced in this range.

## Risks

- Generated-header drift is the primary risk. A wrong mask or shift silently corrupts hardware programming, often without compiler diagnostics.
- Many interrupt `*_CLEAR` masks equal their corresponding `*_OCCURRED` masks. Consumers must avoid read/modify/write patterns that accidentally clear pending interrupts while only intending to inspect status.
- Full-width reserved fields expose opaque registers as writable masks. Any consumer that writes these without ASIC-specific knowledge can alter undocumented PHY behavior.
- Address and high-address fields split surfaces across low/high registers. Consumers must coordinate low/high writes and update locks to avoid transient invalid addresses.
- LUT and indexed debug registers depend on sideband index/write-enable state. Using masks correctly is necessary but not sufficient; register ordering matters outside this header.
- DMCU RAM and mailbox fields expose host access, auto-increment, byte-enable, command, interrupt, and message-in-progress bits. Race handling and polling are external responsibilities.
- The chunk ends mid-family at `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2`, so any whole-family reasoning about perfmon-to-uC enables requires the next chunk.

## Unresolved Cross-Chunk References

- Lines before 4131 likely define the first `UNIPHY_MACRO_CNTL_RESERVED*` entries and earlier DCE register masks; this chunk starts at `UNIPHY_MACRO_CNTL_RESERVED2`, so the UNIPHY reserved family is incomplete here.
- The matching register address macros are not visible in this chunk and must be resolved in sibling ASIC register definition headers.
- Consumer code that interprets fields such as `GRPH_CONTROL`, `OVL_CONTROL1`, `HDMI_CONTROL`, `AFMT_AUDIO_PACKET_CONTROL`, `DMCU_CTRL`, and interrupt status/clear fields is outside this chunk.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` continues past line 7765; this chunk only includes fields through `DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN`.
- Whole-file merged research should reconcile this chunk with neighboring chunks to group repeated generated families, avoid double-counting partially visible register blocks, and identify actual call sites.
