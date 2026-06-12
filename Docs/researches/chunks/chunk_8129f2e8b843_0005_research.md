# Chunk Research: chunk_8129f2e8b843_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 10052-12582

## Scope

This chunk is a generated-style slice of the AMD DCN 3.1.5 register shift/mask header. It defines preprocessor constants for hardware register fields, not executable code. The exported API pattern is:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts in the tail of the `HUBPREQ2` surface-address/control area, covers the rest of the visible HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon metadata for pipe 2 and pipe 3, then enters DPP0 metadata for CNVC, cursor-color, DSCL, and the beginning of CM gamma-correction RAM programming. It ends inside the `CM0_CM_GAMCOR_RAMB_*` section, before the rest of RAM B region tables.

There are no functions, structs, enums, variables, include guards, conditional preprocessor branches, or direct register accesses in this chunk.

## APIs And Data Contracts

- `HUBPREQ2_DCSURF_*` macros define field positions and masks for pipe-2 surface control, flip control, flip interrupts, current and earliest in-use surface addresses, DCC/TMZ flags, stereo flip behavior, and primary/secondary metadata handling. The range begins after the low/high address fields for several primary/secondary surface and metadata address registers.
- `HUBPREQ2_DCN_*`, `HUBPREQ2_*PARAMETERS*`, `HUBPREQ2_PER_LINE_DELIVERY*`, and `HUBPREQ2_CURSOR_SETTINGS` macros describe pipe-2 request expansion, TTU/QoS watermarks, VM aperture/TLB control, destination geometry, prefetch/vblank/flip/nominal timing values, per-line delivery timing, cursor request timing, memory power, and reference-to-pixel-frequency conversion.
- `HUBPRET2_*` macros define pipe-2 return-side hub fields: hubpret control, memory power control/status, read-line controls/readback, interrupt masking/clearing/status, and active read-line status.
- `CURSOR0_2_*` macros define pipe-2 cursor control, surface address, size, position, hot spot, stereo behavior, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON9_*` macros define one display performance-monitor instance: counter select/control fields, counter state/readback, perfmon enable/clear/run/clock controls, compare/cross-trigger fields, interrupt status/ack bits, and high/low counter value fields.
- `HUBP3_*`, `HUBPREQ3_*`, `HUBPRET3_*`, and `CURSOR0_3_*` repeat the same functional surface, request, return, and cursor metadata for pipe 3. The pipe-3 section is more complete within this range, starting at `HUBP3_DCSURF_SURFACE_CONFIG` and running through cursor DMDATA software data.
- `DC_PERFMON10_*` provides the pipe-3-adjacent display performance-monitor metadata with the same counter, state, control, status, and value contracts as `DC_PERFMON9`.
- `CNVC_CFG0_*` and `CNVC_CUR0_*` macros define DPP0 conversion and cursor-color fields: input pixel format, alpha-plane enable, format expansion/conversion/clamp/bypass, floating-point scale/bias by RGB channel, color key controls, alpha LUT values, pre-dealpha, pre-degamma, pre-realpha, coefficient format, and pre-CSC matrix elements for two banks or planes.
- `DSCL0_*` macros define DPP0 scaler and line-buffer fields: coefficient RAM tap selection/data, scaler mode, tap counts, 2-tap controls, manual replicate controls, horizontal/vertical luma and chroma scale ratios and init phases, black color, update/autocal state, overscan, OTG blank windows, recout/MPC geometry, LB data format, LB/DSCL/LUT/OBUF memory power fields, vertical counters, and OBUF controls.
- `CM0_CM_*` macros begin the DPP0 color-management block. Visible fields cover CM control and post-CSC/gamut-remap matrices, bias fields, gamma-correction control/LUT access, RAM A endpoint/slope/base/offset controls, RAM A region tables for regions 0-33, and the start of equivalent RAM B endpoint/slope/base/end/offset controls.

These macros are only the field layout half of the register API. They need matching register offsets from `dcn_3_1_5_offset.h` and runtime register helper code to perform reads or writes.

## Control Flow And Structure

There is no runtime control flow in this header slice. The meaningful control structure is generated register-block ordering:

1. Finish the already-open pipe-2 HUBPREQ surface-control/request-programming block.
2. Define pipe-2 HUBPRET, cursor, and `DC_PERFMON9` field metadata.
3. Define pipe-3 HUBP, HUBPREQ, HUBPRET, cursor, and `DC_PERFMON10` field metadata.
4. Define DPP0 conversion, cursor-color, scaler/line-buffer/output-buffer metadata.
5. Start DPP0 color-management metadata through `CM0_CM_GAMCOR_RAMB_END_CNTL2_G`.

Runtime sequencing is external. Consumers decide when to lock surface updates, program flip/prefetch/QoS values, poll in-use addresses, power memories, update scaler state, write LUT banks, acknowledge interrupts, and read perfmon counters.

## State And Invariants

- Every field should normally have exactly one `__SHIFT` macro and one `_MASK` macro. Chunk boundaries make the requested slice locally incomplete: the first visible line is a trailing mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`, while the chunk ends before the `CM0_CM_GAMCOR_RAMB_END_CNTL2_G` group's following channel/end and RAM B region-table continuation.
- Masks are 32-bit hexadecimal constants with an `L` suffix; shifts are hexadecimal bit positions. Field width is inferred from the mask, not from a C type.
- Pipe-instance naming is encoded in register prefixes. `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9` belong to the visible pipe-2 group; `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10` belong to the visible pipe-3 group.
- Surface and metadata addresses are split into low and high registers, and chroma/secondary variants use `_C` suffixes. Consumers must pair low/high, luma/chroma, primary/secondary, and metadata/surface fields consistently.
- Flip state uses a mix of software-owned controls, pending/status bits, interrupt mask/type bits, write-to-clear style clear bits, stereo selection controls, and delay/min-time fields. The macro names expose these categories, but write semantics are not represented by the constants alone.
- HUBPREQ timing fields are mutually dependent: prefetch, vblank, flip, nominal, TTU, QoS, destination geometry, cursor timing, and per-line delivery fields jointly determine memory request scheduling.
- Memory power fields appear in HUBPREQ/HUBPRET/cursor/DSCL/OBUF contexts and include force, disable, shutdown, light sleep, and status/state bits. Runtime code generally must observe status fields after changing power controls.
- `DC_PERFMON9` and `DC_PERFMON10` pack multiple counters and interrupt/status controls into repeated bit lanes. Counter select/state/value macros follow a regular 0-7 pattern.
- CNVC pre-CSC and CM post-CSC/gamut-remap matrices pack two signed or fixed-point coefficients into one register, with `C11_C12`, `C13_C14`, and similar naming. The header exposes bit slices but not numeric interpretation.
- Gamma-correction region tables use a repeated two-region layout: even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. This is visible for `CM0_CM_GAMCOR_RAMA_REGION_0_1` through `CM0_CM_GAMCOR_RAMA_REGION_32_33`.
- Gamma-correction RAM controls are split by bank (`RAMA`, `RAMB`) and color channel (`_B`, `_G`, `_R`), with separate start, start segment, start slope, start base, end base, end value, end slope, and offset fields.

## Dependencies

- The matching address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` is required to map these field macros to MMIO register addresses.
- AMD display register helper infrastructure consumes generated offset, shift, and mask tables through macros such as register-list and shift/mask-list initializers. This chunk by itself cannot perform `REG_SET`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT`.
- HUBP/HUBPREQ/HUBPRET fields are used by DCN hubp and memory-request programming paths for surface flips, VM/TLB setup, DCC/TMZ metadata, cursor fetch, prefetch, vblank/flip timing, and memory power management.
- DPP CNVC, DSCL, and CM fields are used by DPP conversion, scaler, color-management, LUT, and memory-power code. The same generic DPP code can target different pipe instances by selecting instance-prefixed register tables.
- Performance monitor fields depend on DC perfmon code and event-selection enums or hardware documentation that define what each counter-select value means.
- Semantic encodings for pixel formats, alpha modes, CSC/gamut matrix values, scaler taps/modes, QoS levels, VMIDs, DCC indication blocks, TMZ controls, LUT modes, gamma region segment counts, interrupt type bits, and power-state values are external to this generated mask header.
- The file is hardware ABI metadata generated from AMD register databases. Local source inspection can verify naming and bit layout consistency, but not silicon correctness.

## Risks

- Boundary risk: the first line is only the mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`; its comment and shift macro are immediately before this chunk.
- Boundary risk: the chunk ends in the middle of CM0 RAM B gamma-correction metadata. A merged report must use the next chunk for the remaining `CM0_CM_GAMCOR_RAMB_*` fields and region tables.
- Generated-header drift risk: wrong masks or shifts compile cleanly and can silently program adjacent hardware fields.
- Instance-copy risk: pipe 2 and pipe 3 blocks are highly repetitive. A single prefix, field, or mask mismatch can affect only one display pipe and be hard to spot by visual review.
- Address-pairing risk: low/high address fields, chroma `_C` variants, metadata variants, and current/earliest in-use readbacks must be combined correctly by consumers. A mask can be locally correct but still misused with the wrong companion register.
- Flip/interrupt risk: clear, status, mask, type, pending, and stereo-control fields are packed near each other in flip-related registers. Incorrect read-modify-write handling can clear events, miss pending flips, or break stereo-synchronized flips.
- Timing-programming risk: HUBPREQ prefetch, vblank, flip, TTU, QoS, and per-line delivery fields interact with display timing and memory fabric behavior. A wrong bit slice may cause underflow, missed flips, or unstable display timing instead of an obvious failure.
- Memory-power risk: force/disable/status fields across HUBPREQ, HUBPRET, cursor, DSCL, LB, and OBUF blocks may require strict ordering and polling. Incorrect masks can hang waits or access powered-down hardware memory.
- Scaler and color risk: CNVC, DSCL, CSC, gamut-remap, and gamma LUT masks affect visible image conversion. Errors may appear as color shifts, incorrect alpha handling, scaler artifacts, or corrupted gamma curves.
- Perfmon risk: performance counters and interrupt acknowledgements use dense repeated fields. A mask mismatch can produce misleading diagnostics or inadvertently acknowledge status bits.

## Unresolved Cross-Chunk References

- `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C` starts before this range; only its final mask is visible at line 10052.
- Earlier `HUBPREQ2` address, VMID, pitch, tiling, viewport, request-size, clock, and surface-config fields are outside this chunk.
- The rest of `CM0_CM_GAMCOR_RAMB_*`, any following `CM0_CM_BLNDGAM_*`, shaper, 3D LUT, memory-power, debug, DPP1, and later display-pipe blocks are outside this range.
- File-level license text, include guard, earlier generated register blocks, and final `#endif` are outside the requested lines.
- Register addresses, enum value definitions, hardware reset defaults, reserved-bit rules, write-one-to-clear semantics, lock ordering, polling delays, and end-to-end programming sequences must be resolved from adjacent chunks, `dcn_3_1_5_offset.h`, AMD display runtime code, and hardware documentation.
