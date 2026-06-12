# Chunk Research: chunk_9a2666408f57_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 12072-14858

## Scope

This chunk is a middle slice of the generated DCE 12.0 register shift/mask header. It contains `#define` constants for hardware register fields, not executable C logic. The macros pair each register field with a `__SHIFT` bit offset and a `_MASK` value used by AMDGPU display code to compose, update, or decode memory-mapped display-controller registers.

The requested range begins inside the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` macro group, after its shift definitions and at its mask definitions, and ends after only the first field of `LB0_LB_BUFFER_STATUS`. The range therefore is not syntactically or semantically a complete register-block slice.

## APIs And Data Defined

- DPRX/DCRX fields: tail-end DisplayPort receiver DPHY status flags for symbol/disparity/test-pattern threshold events, SR-lock detection, loss-of-align/deskew, excessive error, deskew FIFO overflow, a spare 32-bit DPHY register, DCRX clock-gating disables, soft resets, light-sleep disables, clock delay controls, test-clock selection, and many full-width `DCRX_PHY_MACRO_CNTL_RESERVED0..379` registers.
- Audio fields: I2S0/I2S1 and SPDIF0/SPDIF1 controls, status bits, CRC-test controls/data, continuous-repeat counts, and `ZCAL_MACRO_CNTL_RESERVED0..4`.
- Azalia fields: repeated index/data windows for `AZF0STREAM0..15`, `AZF0ENDPOINT0..7`, and `AZF0INPUTENDPOINT0..7`. Stream index registers expose 8-bit `AZALIA_STREAM_REG_INDEX` plus `AZALIA_STREAM_REG_WRITE_EN`; endpoint index registers expose 14-bit endpoint register indices; data windows are full 32-bit.
- DCP0 graphics plane fields: enable/control, tiling/swizzle, surface addresses and high address bits, pitch, viewport offsets/start/end, gamma/CSC matrices, update/flip controls, DFQ status, primary-flip interrupts, compression/FBC surface controls, outstanding request limits, prescale, denorm, clamp/round, keying ranges, degamma/gamut/remap, spatial dither, CRC, DVMM PTE controls, GSL, stereosync, rotation, XDMA underflow and flip diagnostics, regamma LUT programming, alpha control, and surface counters.
- LB0 line-buffer fields: data format, memory sizing/status, desktop height, vline/vline2/vblank counters and interrupts, sync-reset selection, black/keyer color registers, buffer level/urgency registers, and the first `LB0_LB_BUFFER_STATUS__LB_BUFFER_EMPTY_MARGIN__SHIFT` macro.

These definitions are an API to the register-access macro layer: code can refer to field names such as `GRPH_SW_MODE`, `REGAMMA_CNTLA_EXP_REGION0_LUT_OFFSET`, or `LB_MEMORY_SIZE` through register-field tables rather than hard-coding bit positions.

## Control Flow

There is no runtime control flow in this header chunk. Control flow appears only in consuming driver code:

- Register helper macros such as `REG_UPDATE`, `REG_UPDATE_N`, `REG_SET`, and related generated field-list machinery select the relevant `__SHIFT` and `_MASK` constants and perform read-modify-write operations on MMIO registers.
- DCE 12.0 display initialization includes this header from files such as `dce120_timing_generator.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, GPIO helpers, and `dce120_resource.c`.
- DCP0 fields feed display-plane programming paths. For example, `GRPH_CONTROL` fields are used by mem-input tiling setup to program GFX9 swizzle, bank, pipe, shader-engine, and color-expansion fields.
- LB0 fields feed transform/line-buffer setup. `dce_transform.h` maps `LB0_LB_DATA_FORMAT`, `LB0_LB_MEMORY_CTRL`, clamp, dither, gamut, CSC, and regamma fields into transform register tables.
- Azalia stream/endpoint fields are indirect register-window controls: consumers write an index field, optionally set a write-enable bit for stream windows, and read or write the paired data register.

## State And Data Effects

- The header itself has no storage and mutates no software state.
- The macros describe hardware state and therefore indirectly control display behavior when consumed: graphics-plane enablement, pixel format/depth, memory tiling, surface base addresses, cursor state, gamma/LUT curves, CSC/gamut transforms, dithering, vblank/vline interrupt state, buffer urgency, and audio stream/endpoint register selection.
- Status/interrupt field groups use common hardware conventions: `*_OCCURRED`/`*_INT_OCCURRED` report latched events, `*_ACK` or clear fields acknowledge them, `*_MASK` fields suppress interrupts, and `*_TYPE` fields select interrupt behavior.
- Many address fields intentionally mask off low bits, commonly shifting addresses by 8 bits with masks such as `0xFFFFFF00L` and using separate 8-bit high-address registers. Consumers must preserve the expected alignment and high/low split.
- Reserved macro groups expose full-width `0xFFFFFFFFL` register payloads but do not define semantics in this chunk.

## Dependencies

- Register offsets and base indices live in the companion `dce_12_0_offset.h`; this chunk only defines field-level masks and shifts.
- The generated naming convention depends on AMDGPU display register helpers that derive field names from `REG_FIELD_LIST` and `*_MASK_SH_LIST` tables.
- DCP0/LB0 consuming tables are outside this file, notably in `drivers/gpu/drm/amd/display/dc/dce/dce_transform.h` and DCE mem-input code.
- The same header is selected by DCE 12.0-specific display sources, so the correctness of these constants depends on DCE 12.0 register layout rather than older DCE 6/8/10/11 layouts or newer DCN layouts.
- Hardware semantics for field values, enumerations, write-one-to-clear behavior, and reserved registers are not documented by this header; they come from ASIC register specifications and consuming driver conventions.

## Risks And Invariants

- Boundary risk: line 12072 starts after the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` shift macros, and line 14858 is followed by the rest of `LB0_LB_BUFFER_STATUS`. Any generated documentation or parser must merge adjacent chunks to recover complete register groups at both edges.
- Shift/mask consistency is the main invariant. A field's mask must correspond to its shift and width; a mismatch would silently corrupt MMIO read-modify-write operations.
- Register-family alignment matters. DCP0 masks must stay aligned with `mmDCP0_*` offsets, and LB0 masks must stay aligned with `mmLB0_*` offsets. Reusing these masks with another generation's offsets can program the wrong bits.
- Full-width reserved macros are risky to write through because the header provides no safe bit-level meaning; consumers should treat them as opaque unless another hardware document defines them.
- Interrupt/status fields can be destructive if misused: writing an ACK or clear bit when intending to update a mask bit can drop pending events.
- Address masks imply alignment. Passing byte addresses without applying the expected shift/mask protocol can truncate low address bits or fail to program high bits.
- The DCP0 regamma and LUT fields are dense and highly positional; swapping region offsets, segment counts, or A/B curve fields would produce wrong color output without an obvious compile-time error.

## Unresolved Cross-Chunk References

- The complete `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` group begins before this chunk.
- The complete `LB0_LB_BUFFER_STATUS` group continues after this chunk, along with later LB0 MVP and DCFE0 blocks.
- The address definitions for all registers in this chunk are in `dce_12_0_offset.h`, outside the requested range.
- Consuming register tables and helper macros that bind these constants into structures are outside this chunk.
- Enumerated meanings for field values, especially graphics formats, swizzle modes, color/gamma modes, audio stream indices, and reserved registers, are not visible here.
