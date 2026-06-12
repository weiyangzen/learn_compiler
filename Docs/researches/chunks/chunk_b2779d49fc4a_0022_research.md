# Chunk Research: chunk_b2779d49fc4a_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 52524-55007

## Scope

This chunk is a generated AMD DCE 12.0 register-field mask header segment. It contains no executable functions; its API surface is the set of `#define` constants that map hardware register fields to bit shifts and masks.

The range begins inside the `DC_COMBOPHYPLLREGS6_VREG_CFG` field block, completes the visible `DC_COMBOPHYPLLREGS6_OBSERVE*` and `DFT_OUT` definitions, then covers these address blocks:

- `dce_dc_dcio_uniphy8_dispdec`: `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159`.
- `dce_dc_dc_combophycmregs8_dispdec`: common fuse, lane power, TX control, lane reset, ZCAL, and RFU fields for COMBOPHY common registers.
- `dce_dc_dc_combophytxregs8_dispdec`: repeated TX lane field definitions for lanes 0 through 3.
- `dce_dc_dc_combophypllregs8_dispdec`: frequency, bandwidth, calibration, loop, regulator, observe, and DFT fields for COMBOPHY PLL 8.
- `dce_dc_dsi0_dispdec`: complete visible DSI0 control, video/command mode, DMA, readback, trigger, timing, BIST, error, interrupt, clock, FIFO, TE, lane, performance, and command-memory power masks.
- `dce_dc_dsi1_dispdec`: DSI1 fields from `DSI1_DISP_DSI_CTRL` through the start of `DSI1_DISP_DSI_HS_TIMER_CTRL`; the chunk ends before the visible DSI1 block is complete.

## APIs

The API convention is consistent across the chunk:

- Each register comment such as `//DSI0_DISP_DSI_CTRL` introduces preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift values are hexadecimal bit positions. Masks are 32-bit field masks with an `L` suffix.
- Several status/error fields define aliases for the same bit, such as `*_STAT` and `*_AK`, `*_ERR` and `*_ERR_CLR`, or `*_MASK` and `*_MASK_MASK`. These names represent hardware semantics rather than distinct bit positions.

The COMBOPHY/UNIPHY portion exposes low-level display PHY programming fields:

- `DC_COMBOPHYPLLREGS6_OBSERVE0/1` and `DFT_OUT` define debug/observation and DFT output extraction fields.
- `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED*` defines 160 full-width reserved registers, each exposing one `UNIPHY_MACRO_CNTL_RESERVED` field with shift 0 and mask `0xFFFFFFFFL`.
- `DC_COMBOPHYCMREGS8_COMMON_*` defines fuse fields, ACI force/override controls, lane power and reset controls, TX common controls, Z calibration controls, and several full-width RFU fields.
- `DC_COMBOPHYTXREGS8_*_LANE{0..3}` repeats lane-local TX command-bus, de-emphasis/margin, global TX controls, and RFU fields for four lanes.
- `DC_COMBOPHYPLLREGS8_*` defines PLL frequency fractional/integer programming, coarse/fine bandwidth controls, calibration, loop control, regulator configuration, observation, and DFT fields.

The DSI0 block is the largest complete API group in this chunk:

- `DSI0_DISP_DSI_CTRL` controls DSI enable, video/command mode enable, data/clock lane enables, PHY lane enables, clock-domain resets, CRTC select, ECC/CRC checking, byte-order flip, pre-trigger, and interleave mode.
- `DSI0_DISP_DSI_STATUS` exposes busy states, FIFO empty/full/overflow states, command/DMA underflow, interleave contention, TE abort, and watermark events; many event bits also have `_CLR` aliases.
- Video-mode registers describe sync/pixel/blanking data types, VSYNC/HSYNC payloads, and video data control.
- Command-mode registers describe command enable behavior, BTA, generic/DCS command packet fields, DMA command/data offsets and geometry, FIFO control, null packets, and display-engine data length.
- Readback and ACK/error registers expose MIPI DSI protocol errors, readback payload words, readback datatype selectors, ACK/error summary bits, and clear aliases.
- Trigger and external TE/reset registers define DMA/DENG/BTA software triggers, hardware trigger selection, external TE muxing, pulse detection, and panel reset.
- Lane, CRC, timer, EOT, BIST, interrupt, clock, FIFO, TE, lane-status, performance, hsync, readback-count, and command-memory power registers complete the DSI0 programming surface.

The DSI1 block mirrors DSI0 naming and bit layout for the portion visible here:

- `DSI1_DISP_DSI_CTRL` through `DSI1_DISP_DSI_ACK_ERROR_REPORT` match the DSI0 control/status/video/command/DMA/readback/error pattern.
- `DSI1_DISP_DSI_TRIG_CTRL`, `EXT_MUX`, software trigger, external reset, CRC, lane-control, `DLN0_PHY_ERROR`, and LP timer fields are visible.
- The final visible lines start `DSI1_DISP_DSI_HS_TIMER_CTRL`, exposing `HS_TX_TO` shift and mask before the chunk ends.

## Control Flow

There is no runtime control flow in this header segment. The effective control flow is compile-time textual substitution:

1. Driver code includes this header, usually together with address-register headers for the same ASIC generation.
2. Call sites combine a register value with these `_MASK` and `_SHIFT` macros to extract or update a bitfield.
3. Writes to status, interrupt, and error registers may use same-bit aliases like `_CLR`, `_AK`, or `_MASK_MASK` to express hardware-specific write-one-to-clear, acknowledge, or interrupt-mask semantics.
4. Repeated DSI0/DSI1 and lane0-lane3 macro families allow common driver helpers to be parameterized by instance or lane, but the header itself contains only concrete macro names.

Any sequencing requirements, polling loops, reset ordering, or interrupt handling are outside this chunk in the driver code that consumes the constants.

## State And Side Effects

This chunk defines symbolic constants only. It has no storage, no function calls, no memory allocation, no direct MMIO, and no side effects by itself.

The state represented by the constants is hardware state in the display PHY and DSI blocks:

- PHY PLL/regulator/debug state in `DC_COMBOPHYPLLREGS6` and `DC_COMBOPHYPLLREGS8`.
- Reserved UNIPHY macro-control state in `DCIO_UNIPHY8`.
- COMBOPHY common lane power, reset, TX, fuse, calibration, and RFU state.
- Per-lane TX command and de-emphasis state for COMBOPHY TX lane 0 through lane 3.
- DSI0 and DSI1 controller state for enable/reset, video and command transmission, DMA memory layout, FIFO state, lane state, TE/reset signaling, BIST, clock gating, performance counters, interrupts, and protocol error reporting.

Side effects happen only when consumers use these macros to read, write, set, clear, or acknowledge the corresponding MMIO fields. The duplicated clear/ack aliases make it especially important that consumers distinguish read status bits from write-one-to-clear or write-one-to-ack operations.

## Dependencies

This generated header depends on adjacent ASIC register metadata:

- Register address definitions for the same register names, likely in the companion `dce_12_0_offset.h` or related DCE 12.0 headers.
- Driver-side register helpers/macros that apply `<field>_MASK` and `<field>__SHIFT` values to build MMIO read-modify-write values.
- The AMD display stack's DSI, DCIO, COMBOPHY, and UNIPHY programming code, which determines the legal ordering and values for these fields.
- Hardware documentation or generated register databases that define the semantics behind opaque names such as `RFU`, `RESERVED`, `DFT`, `ZCAL`, `DENG`, `BTA`, and `TE`.

The DSI1 definitions visibly depend on the DSI0 schema: names and bit positions are duplicated with an instance prefix change. COMBOPHY TX lane definitions likewise depend on a repeated per-lane schema.

## Risks And Edge Cases

- The chunk starts mid-register at line 52524, after earlier `DC_COMBOPHYPLLREGS6_VREG_CFG` shift definitions. A per-file report must merge this with the previous chunk to reconstruct the full `VREG_CFG` field list.
- The chunk ends mid-register at line 55007 in `DSI1_DISP_DSI_HS_TIMER_CTRL`; following DSI1 timeout, timing, BIST, interrupt, clock, FIFO, TE, lane-status, performance, and memory-power fields are expected to continue in the next chunk.
- The `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0..159` block is large and uniform. Because every field is full-width and named reserved, accidental driver writes through these macros could touch undocumented hardware state.
- Several macros include repeated words such as `*_MASK_MASK` and aliases where status and clear names share the same bit. These are generated names, but they are easy to misuse in handwritten code or automated parsers that assume one semantic per bit.
- The DSI0 and DSI1 blocks appear intentionally mirrored. Any manual change to one instance without the other would likely create instance-specific programming bugs.
- Many multi-bit fields are not self-describing in this header; for example `CRTC_SEL`, trigger selectors, datatype selectors, BIST modes, power modes, and PHY timing values need external valid-value definitions.
- Full-width RFU/DFT/readback fields use `0xFFFFFFFFL`. Consumers must preserve appropriate access width and signedness assumptions when porting to code that treats `long` differently.
- Reserved/RFU fields and hardware clear bits can have non-idempotent behavior. The header alone does not encode access type, reset value, or whether bits are read-only, write-one-to-clear, write-one-to-set, or write-protected.

## Unresolved Cross-Chunk References

- Earlier lines before 52524 contain the beginning of `DC_COMBOPHYPLLREGS6_VREG_CFG` and likely prior COMBOPHYPLLREGS6 registers.
- Later lines after 55007 complete `DSI1_DISP_DSI_HS_TIMER_CTRL` and likely mirror the rest of the complete DSI0 block for DSI1.
- Address constants for these masks are outside this chunk; without them, this segment identifies bit positions but not MMIO offsets.
- Call sites that use these macros are outside the header chunk, so actual sequencing, locking, polling, and error-handling behavior cannot be inferred here.
- Hardware access semantics for reserved fields, clear aliases, acknowledge aliases, interrupt masks, and BIST/status fields require generated metadata or driver usage outside this range.
