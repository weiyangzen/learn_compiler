# Chunk Research: chunk_5e75e305a1e8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 1-2374

## Scope And Role

This chunk is the opening slice of the generated AMD DCN 3.2 register shift/mask header. It contains the license, include guard, and 2,173 visible `#define` entries that expose bit positions and bit masks for hardware registers. There are no C functions, structs, enums, loops, or storage declarations in this range.

The header is paired with `dcn_3_2_0_offset.h`: the offset header identifies register addresses, while this file identifies the fields inside each register. DCN 3.2 display code includes both headers from modules such as `dmub_dcn32.c`, `irq_service_dcn32.c`, `hw_translate_dcn32.c`, `hw_factory_dcn32.c`, `dcn32_clk_mgr.c`, and `dcn32_resource.c`.

The visible register groups cover three address-block sections:

- `dcn_dc_dccg_dccg_dfs_dispdec` at lines 26-49, containing `DENTIST_DISPCLK_CNTL`.
- `dcn_dc_dccg_dccg_dispdec` at lines 50-1000, containing DCCG clock, DTO, pixel-rate, audio DTO, reset, and vsync-counter fields.
- `dcn_dc_dmu_rbbmif_dispdec` beginning at line 1002, containing RBBMIF timeout/status fields, GPU timer start-position fields, display interrupt status chains, and interrupt destination selectors.

## APIs And Register Field Surface

The API surface is entirely preprocessor macros in the form:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the unshifted register-word mask.

The only non-field macro in this range is the include-guard definition `_dcn_3_2_0_SH_MASK_HEADER`. Within the requested range there are 1,094 `__SHIFT` macros and 1,078 `_MASK` macros. Some fields have overlapping aliases where status and clear operations share the same bit, for example `DCCG_VSYNC_CNT_INT_CTRL__DCCG_VSYNC_CNT_OTG*_LATCH_INTERRUPT` and `..._CLEAR`.

Major visible field families:

- DCCG/Dentist clock control: `DENTIST_DISPCLK_CNTL` defines DISPCLK and DPPCLK dividers, change toggles, done toggles, and done status bits.
- PHY and stream clock control: `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`, `DPSTREAMCLK_CNTL`, `SYMCLK32_SE_CNTL`, `SYMCLK32_LE_CNTL`, `DTBCLK_P_CNTL`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, and PHY symbol-clock force selectors expose source-select and enable bits for display clock paths.
- Clock-gating controls: `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2` through `5`, and several `*_CGTT_BLK_CTRL_REG` registers expose gate-disable bits and turn-on/turn-off delay fields for DISPCLK, SOCCLK, DPREFCLK, REFCLK, DPPCLK, SYMCLK, DTBCLK, DP stream clocks, HDMI stream clocks, and related roots.
- DTO programming: `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, `DTBCLK_DTO*_PHASE`, `DTBCLK_DTO*_MODULO`, `DPPCLK*_DTO_PARAM`, `DSCCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DSCCLK_DTO_CTRL`, `DCCG_DS_DTO_*`, `DCCG_GTC_DTO_*`, `DCCG_AUDIO_DTO*`, and `HDMISTREAMCLK0_DTO_PARAM` provide phase/modulo, enable, and double-buffer-enable fields.
- Pixel-rate selection: `OTG_PIXEL_RATE_DIV`, `OTG0_PIXEL_RATE_CNTL` through `OTG3_PIXEL_RATE_CNTL`, and `OTG0_PHYPLL_PIXEL_RATE_CNTL` through `OTG3_PHYPLL_PIXEL_RATE_CNTL` define OTG pixel-rate sources, DTO enables/status bits, add/drop pixel controls, pipe DTO source selection, and DIO error fields.
- Timing counters: `MICROSECOND_TIME_BASE_DIV`, `MILLISECOND_TIME_BASE_DIV`, `DCCG_VSYNC_CNT_CTRL`, latch-value registers for OTG0-5, `DC_GPU_TIMER_READ`, `DC_GPU_TIMER_READ_CNTL`, and multiple `DC_GPU_TIMER_START_POSITION_*` registers describe clock-source/divider selection and per-display start-position encodings.
- RBBMIF/DMU diagnostics: `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG` expose timeout delay, timeout clients, invalid-access state, interrupt ack/mask bits, and per-client timeout-disable bits.
- Interrupt status chain: `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE` through `CONTINUE25` expose status bits for OPTC underflow, OTG events, DIG/AUX/HPD events, RBBMIF timeout, WBSCL overflows, MCIF/DWB/CWB events, AUX GTC sync, DCCG vsync latch, MPCC stalls, HUBBUB faults/timeouts, DCPG power up/down, HUBP vblank/vline/timeout/flip, DCIO DPCS errors, AZ audio endpoint events, I2C DDC events, DSC errors, DMCUB mailbox/timer/fault events, DPIA, and MMHUBBUB warmup.
- Interrupt destination controls: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `MPC_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST`, `OTG1_INTERRUPT_DEST`, and the beginning of `OTG2_INTERRUPT_DEST` define routing bits for display interrupt sources.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

1. `_dcn_3_2_0_SH_MASK_HEADER` prevents repeated macro definitions when the header is included more than once in a translation unit.
2. Every register-field macro is then emitted unconditionally inside the guard.

Runtime control flow is in the display driver code that uses these macros through register accessor helpers. Typical use is read-modify-write or field extraction: a caller combines a register offset macro from `dcn_3_2_0_offset.h` with the matching `__SHIFT` and `_MASK` macro from this header to set, clear, or test hardware register fields.

## State And Invariants

This chunk declares no C storage, so it has no mutable state of its own. The state represented by the macros lives in the DCN 3.2 hardware registers.

Important invariants visible in the field definitions:

- Each field's `__SHIFT` should correspond to the least significant set bit in its `_MASK`.
- Repeated channelized families use regular layouts: OTG0-3 pixel-rate controls share the same field layout, PHYPLL A-E resync controls share the same layout, DPPCLK and DSCCLK DTO parameter registers use 8-bit phase and 8-bit modulo fields, and several destination/status blocks repeat per OTG, HUBP, DCPG domain, AUX, or endpoint.
- `DISP_INTERRUPT_STATUS_CONTINUE*` registers use bit 31 as a continuation marker in most chain registers, linking status words to later status words.
- Several destination registers use one bit per interrupt source, so a set bit likely routes that interrupt to an alternate destination or handler path as defined by the hardware spec and driver convention.
- RBBMIF timeout disable is split across two registers: clients 0-31 in `RBBMIF_TIMEOUT_DIS` and clients 32-38 in `RBBMIF_TIMEOUT_DIS_2`.

## Dependencies

The direct dependencies are preprocessor consumers; this header does not include other files. Correct use depends on:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` for the matching register offsets.
- AMD display register helper macros and functions that know how to combine a field value with `*_MASK` and `*__SHIFT` definitions.
- DCN 3.2 display driver modules that include this header, including clock manager, IRQ service, GPIO translation/factory, DMUB, and resource setup code.
- Hardware register documentation or generated source data that defines the authoritative bit layout. This header appears generated and should be treated as a hardware ABI contract rather than hand-authored logic.

## Risks And Edge Cases

- A single wrong mask or shift silently redirects register programming to the wrong hardware bit. For clock, reset, DTO, or interrupt fields, that can cause hangs, missed interrupts, incorrect pixel/audio clocks, or display underflow.
- Macros are global preprocessor names. Since this is a large generated namespace, accidental name reuse with another ASIC generation header in the same translation unit would be hazardous; include sites should use one matching offset/mask generation per ASIC path.
- `0xFFFFFFFFL` masks rely on the consumer treating the register value as a 32-bit quantity. Code using signed `long` carelessly could mis-handle full-width masks on some hosts, though kernel register helpers normally operate on fixed-width integer types.
- Status/clear aliases sharing the same bit require operation-aware callers. Reading an interrupt bit and writing the corresponding clear bit may use the same mask but different register access semantics.
- Many fields are one-bit enable/disable controls with inverted naming, such as `*_GATE_DISABLE` or `*_DTO_FORCE_DIS`. Incorrect boolean polarity is an easy integration bug when wrapping these macros in helper functions.
- The chunk boundary occurs in the middle of `OTG2_INTERRUPT_DEST`; only the first two mask definitions are visible at lines 2373-2374. The remaining `OTG2_INTERRUPT_DEST` masks and later OTG destination families are outside this chunk.

## Unresolved Cross-Chunk References

- The `OTG2_INTERRUPT_DEST` definition starts at line 2354 and continues past line 2374. Later chunks must capture the remaining masks for `OTG2_IHC_V_UPDATE_INTERRUPT_DEST`, snapshot, force-count, force-vsync, trigger, vertical, vstartup, vready, vsync-nom, no-lock, and DRR-total-reach destinations.
- Destination registers for OTG3 and later, plus additional interrupt destination groups after the visible `OTG2_INTERRUPT_DEST` family, are outside this range.
- The closing `#endif` for `_dcn_3_2_0_SH_MASK_HEADER` is far beyond this chunk because the full header is 222,948 lines.
- Whole-file research must merge later chunks to describe the remaining DCN 3.2 register blocks beyond DCCG/DMU/RBBMIF and the interrupt prefix covered here.
- Source-level behavior for each register access is outside this generated header; it must be resolved in the DCN 3.2 driver modules that include both `dcn_3_2_0_offset.h` and this mask header.
