# Chunk Research: chunk_1ea077438caf_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 14859-17353

## Scope and Role

This chunk is a generated AMD DCE 12.0 register shift/mask header slice. It exposes C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM/AMDGPU display code when reading, writing, or composing display controller registers.

The range starts in the middle of the `LB0_LB_BUFFER_STATUS` definition and then covers complete macro groups for multiple display blocks: `DCFE0`, `DC_PERFMON3`, `DMIF_PG0`, `SCL0`, `BLND0`, `CRTC0`, `FMT0`, and much of `DCP1`. It ends in the middle of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`, so both boundaries require adjacent chunks for complete register coverage.

## Visible APIs and Data Definitions

The visible API is entirely macro-based. There are no functions, structs, enums, or executable statements in this range.

- `LB0` tail fields cover line-buffer empty/full status, no-outstanding-request status, MVP AFR flip mode/FIFO reset, MVP flip line number insertion, and MVP swap-lock control.
- `DCFE0` fields cover display frontend clock gating, soft reset controls, memory power control/status for DCP/LUT/regamma/scaler/cursor/LB/blender memories, miscellaneous self-refresh ECO enable, and flush status/clear/deep flush bits.
- `DC_PERFMON3` fields define performance counter setup, counted-value type, hardware stop selectors, counter state selectors, perfmon state/control, interrupt status/ack fields, and high/low counter readout fields.
- `DMIF_PG0` fields define display memory interface pipe arbitration weights, watermark masks, urgency level/ramp/static controls, stutter/self-refresh control, low-power controls, repeater programming, preprocessor check control, and DVMM status.
- `SCL0` fields define scaler coefficient RAM access, scaler mode, tap count, bypass/manual/automatic control, horizontal and vertical filter control/ratios/init phases, round offsets, update lock/status, sharpness, ALU control, coefficient RAM conflict status, viewport start/size, overscan, and mode-change detection/masking.
- `BLND0` fields define blender alpha/global-gain and mode controls, SM control, stereo/multiplane control, update timing/lock controls, underflow interrupt status/mask/ack, V-update lock, and register update status.
- `CRTC0` fields define timing, sync, trigger, flow-control, stereo, status, count, blanking, interlace, field indication, pixel readback, snapshot, start-line, interrupt, update-lock, test-pattern, MVP in-band, master enable/mode, colors, vertical interrupts, CRTC CRC windows/results, external timing sync, static-screen, 3D structure, GSL, range timing interrupt, and DRR control bitfields.
- `FMT0` fields define formatter clamp components, dynamic expansion, formatter control, bit-depth/dither/truncation settings, random seeds, clamp mode, CRC mask/result fields, side-by-side stereo, and 4:2:0 hblank early start.
- `DCP1` fields begin the second display controller pipe's DCP register masks: graphics enable/control, LUT bypass, swap, primary/secondary surface addresses and high address bytes, pitch, viewport offsets/start/end, input gamma, graphics update/flip/in-use status, DFQ, interrupts, compression address/pitch, outstanding request limits, prescale, input/output CSC matrices, common matrix A/B transforms, denorm/round/clamp/keying/degamma/gamut remap, spatial dither, cursor control/address/position/hotspot/color/update/stereo, DC LUT programming, DCP CRC, DVMM PTE control/arbitration, flip rate, GSL, LB data gap, stereo sync flip, hardware rotation, XDMA underflow detection control, regamma LUT and region programming, alpha control, and XDMA recovery surface address fields.

Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted mask.

Some fields naturally produce names ending in `MASK_MASK`, for example `DCP1_REGAMMA_LUT_WRITE_EN_MASK__REGAMMA_LUT_WRITE_EN_MASK_MASK` or XDMA interrupt mask fields. These are generated names for hardware fields whose own names include `MASK`, not typographical errors visible from this chunk.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants into driver code. At runtime, control flow is in consumers that use these constants with AMD register helpers to:

- isolate a field from a 32-bit register value with `(value & FIELD_MASK) >> FIELD_SHIFT`;
- compose a field by shifting a value and masking it before a write;
- update one field while preserving unrelated register bits;
- poll status/interrupt/ack fields for display pipeline state.

The register groups imply a common display-programming sequence outside this header: enable clocks/resets and memory power (`DCFE0`), configure memory fetch and watermarks (`DMIF_PG0`), configure scaler/blender/CRTC/formatter pipe state (`SCL0`, `BLND0`, `CRTC0`, `FMT0`), then program graphics plane, color, cursor, LUT/regamma, and flip state (`DCP1`). That sequence is inferred from register naming only; it is not implemented in this chunk.

## State and Hardware Semantics

The macros describe hardware state, not software storage.

- Status fields expose live or latched hardware state, such as line-buffer empty/full conditions, no-outstanding-request state, flush completion, performance counter active/interrupt state, DMIF DVMM status, scaler coefficient RAM conflicts, blender underflow, CRTC status/position/frame counters, CRC results, and XDMA cache underflow status.
- Control fields drive persistent hardware configuration, such as clock gates, soft resets, memory power modes, watermarks, scaler ratios, CRTC timing, formatter dithering, graphics surface addresses, color-space matrices, LUT/regamma tables, cursor parameters, GSL sync behavior, and DVMM PTE behavior.
- Ack and clear fields appear throughout the chunk (`*_ACK`, `CLEAR_*`, interrupt ack bits). Their write semantics must be verified against the hardware programming guide or driver call sites; this header only provides bit positions.
- Address fields are split into low/high register halves for graphics, cursor, compression, and XDMA recovery surfaces. The low address fields often start at bit 8 and use masks such as `0xFFFFFF00L`, while high fields cover upper address bits.
- Repeated indexed region registers, especially regamma `REGION_0_1` through `REGION_14_15`, pack two neighboring regions into one register with low and high half fields for LUT offset and segment count.

## Dependencies

- This header slice depends on the rest of `dce_12_0_sh_mask.h` for complete register coverage. The chunk boundaries cut through two register definitions and omit many sibling pipe instances.
- Consumers need matching register address definitions, typically from the paired DCE 12.0 address header (`dce_12_0_d.h`) or generated register-offset headers, because this file only defines shifts and masks.
- Downstream code normally uses these constants through AMDGPU/DC register helper macros such as field set/get/update helpers and MMIO read/write wrappers. Those helpers are outside this chunk.
- Hardware meaning depends on the DCE 12.0 display block specification. The header records numeric bit layouts but does not define value enumerations, legal ranges, write ordering, reset values, or side effects.
- The file is generated-style data and must stay synchronized with other generated ASIC register headers for the same IP version, including address, default, and field-value headers when present.

## Risks and Invariants

- The range starts after `LB0_LB_BUFFER_STATUS__LB_BUFFER_EMPTY_MARGIN__SHIFT` and ends before the masks for `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`. Any per-file merge must combine adjacent chunks to avoid treating these register groups as incomplete.
- A wrong shift/mask pair can silently corrupt hardware programming. These constants are shared low-level definitions, so errors can affect modesetting, page flips, power management, cursor, CRC, or underflow handling.
- Many one-bit fields are status, mask, or ack bits with similar names. Confusing `*_STATUS`, `*_MASK`, and `*_ACK` fields in callers can lose interrupts, clear latched events unexpectedly, or leave events masked.
- Multi-bit fields have implicit width constraints that are not expressed by the macros. Callers must clamp or validate values before shifting them into fields such as scaler ratios, CRTC timing, surface addresses, LUT indexes, regamma slopes, and matrix coefficients.
- Register families are instance-specific. This chunk includes pipe/block `0` for `DCFE`, `DMIF_PG`, `SCL`, `BLND`, `CRTC`, and `FMT`, but includes `DCP1` rather than `DCP0`. Callers must use the mask set matching the address instance they program.
- Fields named with repeated `MASK` suffixes can be misread by tooling or reviewers. They are valid generated symbols, but search/report tooling should avoid collapsing them as duplicates.
- Address fields with low bits omitted imply alignment requirements. Software that writes unaligned physical/GPU addresses may lose low bits or program invalid surface locations.
- Power, reset, and clock-gating fields can have ordering requirements with status polling. The macros alone do not encode those waits or dependencies.

## Unresolved Cross-Chunk References

- The beginning of `LB0_LB_BUFFER_STATUS` is in the previous chunk, including at least `LB_BUFFER_EMPTY_MARGIN__SHIFT` and preceding LB0 urgency/status definitions.
- The rest of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` continues after line 17353, including later XDMA underflow interrupt mask/ack shifts and all masks for the same register.
- Other DCP1 registers after XDMA underflow status, plus later display blocks and pipe instances, are outside this chunk.
- The corresponding address macros for every register group are outside this `_sh_mask` file slice and must be resolved from the generated address headers during whole-file or folder-level research.
- Actual control-flow use of these fields is not visible here; driver call sites in AMDGPU/DC decide programming order, polling loops, interrupt semantics, and validation of field values.
