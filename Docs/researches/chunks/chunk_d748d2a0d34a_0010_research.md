# Chunk Research: chunk_d748d2a0d34a_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 22472-24969

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It exports C preprocessor macros only; there are no functions, structs, inline helpers, branches, or runtime data definitions in this range. Each visible register field normally has paired `__SHIFT` and `_MASK` macros whose names encode hardware block, register, and field.

The chunk begins mid-register in the tail of the DPG3 block, starting with `DPG3_DPG_OFFSET_SEGMENT` masks and `DPG3_DPG_STATUS`, then covers OPP/OPPBUF/DSCRM/perfmon/ODM/OTG mask definitions. It ends mid-OTG2 register at `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT`; the paired mask and later OTG2 registers continue after this chunk.

## APIs And Exported Macros

Visible macro families:

- `DPG3_*`: tail of display pipe generator 3 segment offset/status fields, including `DPG_X_OFFSET`, `DPG_SEGMENT_WIDTH`, and `DPG_DOUBLE_BUFFER_PENDING`.
- `OPPBUF3_*`: output pixel processor buffer 3 control and 3D parameter fields such as active width, display segmentation, overlap pixels, pixel repetition, dummy RGB data, and padded segment pixels.
- `OPP_PIPE3_*`: OPP pipe 3 clock and digital-bypass fields.
- `OPP_PIPE_CRC3_*`: OPP pipe CRC 3 enable/control, mask, and result macros for ARGB/C components.
- `OPP_TOP_*` and `OPP_ABM_*`: top-level OPP clock-gating/test-clock/ABM clock-status fields and ABM BLPWM selection.
- `DSCRM0_*`, `DSCRM1_*`, `DSCRM2_*`: DSC remap/forwarding controls, OPP pipe source selection, double-buffer pending status, and forward-enable status.
- `DC_PERFMON14_*`: performance counter 14 control, state, perfmon control, interrupt/status/ack bits, and low/high counter-value access fields.
- `ODM0_*` through `ODM3_*`: OPTC input/ODM segment routing, DSC data format, bytes per pixel, segment/slice widths, input clock controls, memory selection, and spare register masks.
- `OTG0_*` and `OTG1_*`: complete visible timing-generator macro sets for horizontal/vertical timing, syncs, triggers, force-count, flow control, stereo/interlace, status counters, snapshots, interrupts, double-buffer/update locks, blank color, vertical interrupts, CRC windows/data, static-screen detection, 3D structure, global sync lock, GSL, vupdate keepout, DRR, DTO, request control, DSC start position, pipe update status, and spare register.
- `OTG2_*`: starts another timing-generator instance and reaches through interrupt control and `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` within this chunk.

These macros are the API surface for C code that uses generic register-field helpers, usually by passing a register field token that expands to a shift/mask pair. The naming convention is therefore part of the interface: consumers depend on exact prefixes, suffixes, hex values, and one-to-one shift/mask pairing.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is declarative:

1. Address-block comments group macros by hardware register block.
2. Register comments introduce the following field macros.
3. For each field, a `__SHIFT` macro gives the low bit position and a `_MASK` macro gives the bit mask.
4. Repeated hardware instances reuse the same field layout with different instance prefixes, especially `ODM0`-`ODM3` and `OTG0`-`OTG2`.

Runtime control flow is in downstream DRM/DC code that includes this header and performs register read/modify/write operations.

## State Model

The state represented here is hardware register state, not host memory state. Important state categories visible in this chunk include:

- Double-buffer and update state: `*_DOUBLE_BUFFER_PENDING`, `OTG*_OTG_UPDATE_PENDING`, update locks, update-instantly bits, DRR timing update pending bits, and pipe update pending bits.
- Clock/power gating state: `OPP_PIPE_CLOCK_EN`, `OPP_PIPE_CLOCK_ON`, OPP top ABM clock-on status, ODM input clock enable/on/gate-disable, and OTG clock control.
- Timing state: OTG horizontal/vertical totals, blank ranges, sync ranges, DRR min/max/mid totals, startup/update/ready parameters, DTO phase/modulo, and DSC start position.
- Interrupt/status state: underflow status/clear in ODM, V-total events, trigger events, snapshot/force-count/force-vsync interrupts, vertical interrupts, DRR interrupts, perf counter interrupts, and CRC status controls.
- Diagnostic/readback state: OPP/OTG CRC result/data fields, pixel data readback, frame/VF/HV counters, static-screen counters, and perfmon counter values.
- Routing/configuration state: DSC forwarding source selection, ODM segment source selection, OTG output mux, trigger source pipe selection, global sync/GSL selection, and manual flow-control selection.

Several macros expose write-one-style clear/ack fields by name (`*_ACK`, `*_CLEAR`, `*_INT_ACK`), but this header does not encode access semantics beyond bit positions and masks.

## Dependencies

This chunk depends on the wider generated-header contract in `dcn_3_0_1_sh_mask.h`:

- Include guards, generation metadata, register address macros, and other instance definitions are outside this range.
- Consumers need matching register-offset headers and access helpers elsewhere in the AMDGPU DCN stack; this chunk only supplies shift/mask constants.
- The field names must match companion register-list headers and driver tables that use macro-token concatenation.
- Repeated instance layouts imply dependency on hardware register symmetry across OPP/ODM/OTG instances. The chunk itself does not validate that symmetry.

There are no direct `#include` directives or C type dependencies in this range.

## Risks

- A single incorrect mask or shift can silently corrupt unrelated hardware fields during read/modify/write operations.
- Missing or mismatched shift/mask pairs are high risk because many AMD register helper macros assume both names exist for a field token. This chunk ends with `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` while the corresponding mask is outside the requested line range.
- Repeated instance blocks are mechanically similar; copy/generation errors can affect one pipe while leaving other pipes apparently correct.
- Several masks use high bits such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; signedness assumptions around `long` constants can be compiler/architecture-sensitive if downstream code does not cast consistently.
- Status, ack, and clear fields are represented with the same macro style as normal configuration fields. Driver code must know the hardware access semantics from register documentation or higher-level tables.
- The chunk boundary starts after `DPG3_DPG_OFFSET_SEGMENT` shift definitions and ends before the full `OTG2_OTG_UPDATE_LOCK` and later OTG2 block, so local review alone cannot prove pair completeness.

## Unresolved Cross-Chunk References

- Lines before 22472 define the beginning of the DPG3 block, including the `DPG3_DPG_OFFSET_SEGMENT` shift macros for masks that appear at lines 22472-22473.
- The full file context before this chunk likely contains include guards and earlier pipe instances (`DPG0`-`DPG2`, earlier OPP/CRC/perfmon blocks) needed to understand naming regularity.
- Lines after 24969 contain `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK_MASK`, `OTG2_OTG_DOUBLE_BUFFER_CONTROL`, and the remainder of the OTG2 timing-generator block.
- Address and register offset definitions are not in this chunk; consumers must combine these masks with companion address headers to perform actual MMIO.
- Any validation of whether `OTG0`, `OTG1`, and `OTG2` layouts are intentionally identical requires adjacent chunks containing complete OTG2 and later OTG instances.
