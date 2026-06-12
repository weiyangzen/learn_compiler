# Chunk Research: chunk_21a11377cca4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 6045-9071

## Scope

This chunk is a generated-style register definition slice from the AMD DCE 11.2 display register header. It contains 3,027 visible `#define` entries and no C declarations, functions, structs, enums, or executable statements.

The range starts in the middle of the DisplayPort Multi-Stream Encoder SAT register family and ends in the middle of the COMBOPHY TX lane register family. Most entries are `mm...` memory-mapped register offsets, with some `ix...` indexed-register/debug selector constants. Generic names usually alias instance 0, while instance-qualified names expose all hardware blocks present for this ASIC generation.

## APIs And Data Defined

- DisplayPort and AUX definitions cover remaining DP MSE SAT/update/status/debug registers for DP0-DP8, then AUX control/status/data/DPHY/GTC/debug registers for AUX0-AUX5.
- DVO and FBC definitions expose DVO output/control/CRC/debug registers and frame-buffer compression control, LUT, debug, status, alpha, and misc registers.
- FMT, LB, MVP, SCL, and SCLV definitions expose display pipe formatting, line-buffer, multi-view path, scaler, viewport, overscan, mode-change, coefficient RAM, CRC, dither, clamp, and debug registers. The main six-pipe blocks use instance offsets for 0-5; video/variant blocks such as `SCLV` and `LBV` use two instances.
- Color and surface pipeline definitions include `COL_MAN*`, input/output CSC matrices, prescale, denorm clamp, gamma correction LUT and PWL controls, `UNP*` surface address/pitch/viewport/update/CRC/rotation/debug registers, plus `PACK` and FIFO error registers.
- Legacy VGA definitions include sequencer, CRTC, graphics, attribute, DAC, VGA render/source/memory/cache/interrupt/debug registers, and indexed selectors such as `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*`.
- Display memory interface and page generator definitions cover `DPG*`, `DMIF_PG*`, `DPGV*`, and `DMIFV_PG*` arbitration, watermark, urgency, stutter, P-state, repeater, debug, and DVMM-related registers.
- Audio definitions cover Azalia/HDA root, function, converter, pin, stream, endpoint, input endpoint, descriptor, CORB/RIRB, immediate command, wall-clock, payload, DTO, CRC, DMA, clock-gating, and memory-power registers. Several constants mirror HDA architectural offsets and intentionally share numeric values.
- Later display definitions cover blender (`BLND*`, `BLNDV*`), writeback/converter (`WB`, `CNV`), display front end (`DCFE*`, `DCFEV*`), hot-plug detect (`HPD0`-`HPD5`), display controller (`DCO`, `DISP`, `DIG`, `DPDBG`), I2C/DDC, CRTC video (`CRTCV*`), XDMA master/slave, and the start of COMBOPHY command-bus TX lane registers.

## Control Flow

There is no local control flow in this chunk. The preprocessor substitutes these constants into consuming AMD DRM display code at compile time.

Runtime control flow is external: driver code chooses a display engine, pipe, link, AUX channel, audio endpoint, HPD line, XDMA pipe, or PHY instance, then uses the matching `mm...` offset with register read/write helpers. Indexed `ix...` values are used with surrounding index/data register pairs such as debug, VGA, Azalia codec, sink-info, and audio descriptor interfaces.

## State And Data Effects

- This header mutates no state by itself. It names hardware state that consumers may read, write, poll, or use for interrupt handling.
- Writes through these offsets can affect display timing, scaling, line-buffer behavior, color conversion, gamma, underrun/underflow reporting, AUX/I2C transactions, audio codec configuration, HPD behavior, memory power, clock/reset state, XDMA transfers, and PHY programming.
- Many generic macros intentionally duplicate an instance-0 macro value, for example a base register such as `mmFMT_CONTROL` matching `mmFMT0_FMT_CONTROL`. Consumers must choose generic versus instance-qualified forms consistently.
- Some unrelated-looking HDA architectural registers intentionally share small offsets, such as CORB/RIRB pointer/control/status/size aliases and immediate command index/data aliases. In those cases, the access width or index/data protocol determines the semantic field, not the raw numeric value alone.

## Dependencies

- The values depend on the DCE 11.2 ASIC register map and are consumed by AMDGPU DRM display code that includes this generated header.
- Bitfield interpretation is outside this chunk, typically in companion shift/mask headers for the same ASIC family and in display engine source files that pair these offsets with `*_MASK`, `*_SHIFT`, `RREG32`, `WREG32`, indexed-register, or register-sequence helpers.
- Instance families must stay aligned with higher-level resource counts: DP0-DP8, AUX0-AUX5, FMT/LB/SCL/DMIF/BLND/DCFE pipe instances 0-5, video variants 0-1, HPD0-HPD5, XDMA pipes/channels 0-5, and COMBOPHYTXREGS instances 0-7.
- The `ix...` constants depend on consumers first selecting the correct index/data register window. Their small numeric values are not global MMIO offsets.

## Risks And Invariants

- This range is not syntactically or semantically standalone. It starts after earlier `DP_MSE_SAT0` definitions and ends while `CMD_BUS_TX_CONTROL_LANE2` instance definitions are still continuing.
- Register aliases are intentional. Deduplicating equal numeric constants or renaming generic macros to only instance-qualified names would break existing call sites and generated-register conventions.
- The `mm` and `ix` namespaces must not be mixed. Treating an `ix...` selector as an MMIO offset, or using an `mm...` index/data register without the correct selector, would target the wrong hardware state.
- Instance numbering encodes physical block layout. Off-by-one instance selection can program another display pipe, AUX engine, HPD line, audio endpoint, XDMA pipe, or PHY lane.
- Address values are hardware-contract data. Formatting-only edits are low value, while manual value changes are high risk unless validated against the ASIC register database.
- The chunk mixes modern display blocks with legacy VGA and HDA architectural offsets. Numeric collisions are expected in those local address spaces and should not be treated as duplicate-definition bugs without checking the access path.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the DP MSE register family, including earlier `DP_MSE_RATE` and `DP_MSE_SAT0` entries.
- The next chunk contains the continuation of COMBOPHY TX lane definitions after `mmDC_COMBOPHYTXREGS2_CMD_BUS_TX_CONTROL_LANE2`.
- Register bit masks, shifts, reset values, and field semantics are not visible in this `_d.h` chunk.
- Actual read/write ordering, locking, polling timeouts, interrupt handling, and hardware sequencing live in AMD display driver source files outside this header.
- The generator or authoritative register database for `dce_11_2_d.h` is not present in this chunk, so value provenance cannot be verified locally.
