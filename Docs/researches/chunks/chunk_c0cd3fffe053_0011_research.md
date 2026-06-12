# Chunk Research: chunk_c0cd3fffe053_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 22125-24343

## Scope

This chunk is a generated-style C preprocessor register field header section for AMD DCN 3.5.1 display hardware. It contains only `#define` constants for register field bit shifts and masks. There are no functions, types, executable statements, include directives, or local data objects in this range.

The chunk starts in the middle of the `OTG1_OTG_STATIC_SCREEN_CONTROL` field list and then completes late OTG1 timing-generator fields, complete OTG2 and OTG3 timing-generator field families, shared GSL/OPTC/ODM/perfmon field families, and a large DC I2C/DDC block. It ends in the middle of `DC_I2C_READ_REQUEST_INTERRUPT` masks.

## APIs and Exported Macros

The public surface is the set of C macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the starting bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Callers normally combine these macros with register access helpers elsewhere in the AMD display driver, for example to shift a field value into place, mask a value out of a register read, or build tables consumed by generated register accessor code. This chunk itself does not provide such helpers.

Major macro families visible in this range:

- `OTG1_*`: the tail of OPTC/OTG1 static screen, 3D structure, GSL gap/control/windows, master update lock, vstartup/vupdate/vready, global sync status, global control, DRR, DTO, DSC start position, pipe update status, and spare register fields.
- `OTG2_*`: a complete-ish OTG2 timing generator block covering horizontal/vertical timing totals, blanking/sync, trigger A/B control, force-count, stereo, interlace, pixel readback, status counters, snapshot, interrupt, update lock, double buffering, vertical interrupts, CRC windows/data/signatures, static screen, GSL/global update, DRR, DTO, DSC, pipe update, and spare register fields.
- `OTG3_*`: the same repeated field families as OTG2, with register names renamed from `OTG2_` to `OTG3_`.
- Shared display timing/control blocks: `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON15_*`: performance counter control/state and perfmon counter/value/interrupt-misc field macros.
- `DC_I2C_*`: DC I2C controller, arbitration, interrupt, software status, DDC1-DDC5 hardware status/speed/setup, transaction descriptor, data, EDID detect, and the beginning of read-request interrupt masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual macro ordering. That ordering still matters to readers and generators because related fields are grouped by register: all shift definitions for a register generally appear before the corresponding mask definitions, and repeated blocks for OTG2 and OTG3 preserve the same field order.

The effective usage flow happens outside this header:

1. A driver source includes this header together with address definitions and register access helpers.
2. Code selects a register field macro pair, such as a `__SHIFT` and `_MASK`.
3. The helper code uses the mask and shift to encode, update, or decode MMIO register fields.

No conditional compilation, computed constants, macro functions, or dependencies on earlier macro expansion are visible in this line range.

## State and Data Model

The state modeled here is hardware register state, not software-owned mutable state. Each macro encodes a fixed bit layout for DCN 3.5.1 display registers.

Key state domains represented:

- OTG timing state: horizontal/vertical totals, blanking intervals, sync windows, nominal/current counters, frame counters, interlace status, stereo eye state, snapshot counters, and CRC collection state.
- Synchronization and update state: global sync interrupt/status bits, master update locks, double-buffer update pending bits, GSL readiness and vsync-gap status, vupdate keepout windows, global control selection, and pipe update pending flags.
- Trigger and interrupt state: trigger A/B controls and manual triggers, force-vsync/force-count events, vertical interrupt controls, DRR timing/reach events, and OTG interrupt mask/type bits.
- Power/status state: ODM memory power force/disable/status fields and OPTC clock gate/on/test clock controls.
- Perfmon state: DC perfmon15 event selection, counter modes, counter state selectors, counter values, and value-interrupt misc controls.
- I2C/DDC state: controller enable/status, arbitration ownership, interrupt masks/types/acks, DDC hardware status for channels 1-5, channel speed/setup timing, transaction descriptors, indexed data access, EDID detect timing, and DDC read request interrupt status/mask/ack bits.

Most field widths are inferable from masks. Common examples include 15-bit timing positions with `0x00007FFF`/`0x7FFF0000`, 24-bit frame counts with `0x00FFFFFF`, full-width DTO/perfmon/spare values with `0xFFFFFFFF`, and bit-packed event/status fields in low, middle, and high register bytes.

## Dependencies

This chunk depends on the larger generated register-header ecosystem rather than local code:

- Address/register-name definitions for the same DCN 3.5.1 blocks are expected in neighboring `*_offset.h` or related ASIC register headers.
- Driver-side register helpers in AMDGPU/DC code are expected to consume `__SHIFT` and `_MASK` macros consistently.
- The repeated naming contract across OTG instances is important: code generation, table initializers, or macro composition may rely on replacing instance numbers such as `OTG2_` and `OTG3_`.

No external headers, libraries, or symbols are referenced directly in this chunk.

## Risks and Correctness Notes

- Because this is a hardware ABI map, a wrong bit position or mask silently misprograms display hardware. The highest-risk fields are control/clear/ack bits, interrupt mask/type bits, update locks, clock control, DRR timing, CRC selection, and I2C arbitration/transaction fields.
- The chunk is highly repetitive. Copy-generation drift between OTG2 and OTG3, or between DDC1-DDC5 setup/speed groups, would be easy to miss in review.
- Some macro names naturally contain repeated `MASK`, for example fields named `..._MSK` or `..._MASK` produce macro names like `..._MASK_MASK`. This is intentional naming from the source register field, but downstream scripts that split on suffixes must handle it carefully.
- Numeric constants use the `L` suffix and are intended as 32-bit register masks. Consumers should avoid sign-extension assumptions for high-bit masks such as `0x80000000L`.
- The report range includes partial register groups at both boundaries, so a merged per-file report must not treat the first or last group here as complete without adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 22125 are needed for the beginning of `OTG1_OTG_STATIC_SCREEN_CONTROL`, including at least the earlier shift definitions for `OTG_STATIC_SCREEN_EVENT_MASK` and `OTG_STATIC_SCREEN_FRAME_COUNT`.
- Lines before 22125 likely contain the earlier OTG1 timing, trigger, status, CRC, and vertical interrupt families that make OTG1 comparable to the complete OTG2/OTG3 blocks visible here.
- Lines after 24343 are needed to finish `DC_I2C_READ_REQUEST_INTERRUPT`; this chunk stops after `DC_I2C_DDC4_READ_REQUEST_OCCURRED_MASK`, before the remaining DDC4, DDC5, DDC6, DDCVGA, ack-enable, and interrupt-type mask definitions.
- Later chunks likely continue the DC I2C block with additional control/status registers beyond read-request interrupts.

