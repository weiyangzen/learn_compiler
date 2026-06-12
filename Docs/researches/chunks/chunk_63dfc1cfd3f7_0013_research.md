# Chunk Research: chunk_63dfc1cfd3f7_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 29940-32397

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice for OPTC/OTG timing-generator registers. It contains only preprocessor constants: no functions, structs, runtime branches, or storage definitions are declared in the chunk.

The visible range starts at `OTG3_OTG_V_TOTAL` after the earlier OTG3 horizontal timing fields, completes the remainder of the `dce_dc_optc_otg3_dispdec` field definitions, covers the full `dce_dc_optc_otg4_dispdec` block, and starts the `dce_dc_optc_otg5_dispdec` block through the first `OTG5_OTG_DSC_START_POSITION` shift macro. The range ends before the remaining `OTG5_OTG_DSC_START_POSITION` macros and before `OTG5_OTG_PIPE_UPDATE_STATUS`.

## APIs And Data Defined

- Public preprocessor API consists of `#define` names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk defines 710 OTG3 macros, 730 OTG4 macros, and 705 OTG5 macros in the requested line range.
- OTG3 coverage starts with vertical total and dynamic refresh controls, then includes vertical blank/sync, trigger A/B controls, force-count, flow-control, stereo, master enable/control, blanking, abort/interlace, readback/status counters, snapshots, interrupts, update locks, double-buffer status, blank/black color, vertical interrupts, CRC controls/data/windows, static screen detection, 3D structure, GSL timing, clock, global sync/update-lock, manual flow, range timing, DRR, request, DSC start, pipe-update status, and spare register masks.
- OTG4 coverage is a complete address block from `OTG4_OTG_H_TOTAL` through `OTG4_OTG_SPARE_REGISTER`, mirroring the same timing-generator field families for pipe 4.
- OTG5 coverage begins with `OTG5_OTG_H_TOTAL` and proceeds through timing, V-total/DRR, trigger, control, status, CRC, static screen, GSL, update-lock, manual flow, range timing, DRR, request, and the first `OTG5_OTG_DSC_START_POSITION__OTG_DSC_START_POSITION_X__SHIFT` macro.
- Common field widths are visible through masks: 15-bit horizontal/vertical positions use `0x00007FFFL` and `0x7FFF0000L`, frame counters use 24-bit or 31-bit masks, 10-bit color components use `0x000003FFL`/`0x000FFC00L`/`0x3FF00000L`, and many control/status fields are single-bit flags at fixed bit positions.

## Control Flow

There is no direct control flow in this header range. Runtime behavior is indirect:

- DCN 2.1 display code includes this file alongside `dcn_2_1_0_offset.h`; the offset header supplies register addresses while this file supplies field positions and masks.
- Register-list and mask-list macros in display code, such as the OPTC timing-generator `SRI(...)` and `SF(..., mask_sh)` patterns, expand these constants into register tables and shift/mask tables.
- Driver functions outside this chunk use those tables with register helper macros to program timing, blanking, interrupts, CRC capture, stereo, GSL synchronization, dynamic refresh, double buffering, and update-lock behavior for individual OTG instances.
- The pipe instance number is encoded in the macro prefix (`OTG3`, `OTG4`, `OTG5`), so the control flow that chooses a timing generator elsewhere determines which prefixed constants are compiled into a given object table.

## State And Data Effects

- The chunk itself has no mutable state. It only affects compilation by making symbolic constants available to C preprocessor expansions.
- Runtime state affected by consumers includes hardware register fields in OTG3, OTG4, and OTG5 timing-generator blocks.
- Fields in this chunk describe state/control for V-total min/max/mid DRR programming, VSTARTUP/VUPDATE/VREADY global sync events, master update locks and keepout windows, GSL lock coordination, interrupt enable/status/clear/type bits, CRC capture configuration and readback data, blank/black color programming, stereo/3D status, and pending update status.
- Several status and clear bits share registers, for example interrupt status/clear fields and trigger occurred/clear fields; consumers must use the masks with read-modify-write helpers that preserve unrelated bits.

## Dependencies

- Header guard and copyright/license context are outside the chunk at the top of `dcn_2_1_0_sh_mask.h`.
- Register address dependencies are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`; this chunk only supplies bit layout.
- Known include sites for this specific DCN 2.1 mask header include `dmub_dcn21.c`, `irq_service_dcn21.c`, `hw_factory_dcn21.c`, `hw_translate_dcn21.c`, and `dcn21_resource.c`.
- Display core OPTC headers define the generic register and mask-shift list contracts that consume these names. The macro naming must match those `SF(register, field, __SHIFT/_MASK)` expansions exactly.
- The definitions are hardware ABI data. Correctness depends on AMD register database generation and on matching the DCN 2.1 ASIC block layout for Renoir-era display hardware.

## Risks And Invariants

- Bit positions and masks must remain paired. A correct `__SHIFT` with a stale `_MASK`, or vice versa, would silently write or read the wrong hardware bits.
- OTG3/OTG4/OTG5 blocks are intentionally repetitive. Bulk edits can easily change one instance but not its siblings, creating per-pipe behavior differences that are hard to detect from normal compilation.
- The chunk ends mid-register: only one `OTG5_OTG_DSC_START_POSITION` shift macro is in range, while the line-number-immediate continuation contains the line-number field and both masks. Any merge or analysis must not treat this chunk as a complete OTG5 block.
- Several fields are write-one-to-clear or event/status style by naming (`*_CLEAR`, `*_ACK`, `*_OCCURRED`, `*_INT_STATUS`). Misusing masks as ordinary writable configuration fields can lose interrupts or clear latched hardware events.
- Integer constants use `L` suffixes and 32-bit mask layouts. Formatting or generation changes must preserve these literal values exactly for C preprocessor arithmetic and register helper initializers.
- The macro namespace is global within a translation unit. Names must stay unique and synchronized with offset-header register names for the `SRI`/`SF` macro layers to compile.

## Unresolved Cross-Chunk References

- OTG3 horizontal timing definitions immediately before line 29940 are outside this chunk.
- The rest of `OTG5_OTG_DSC_START_POSITION` and all later OTG5 fields, beginning with `OTG5_OTG_PIPE_UPDATE_STATUS`, are after line 32397.
- Earlier chunks likely contain OTG0, OTG1, OTG2, and the beginning of OTG3; later chunks likely finish OTG5 and continue to subsequent DCN register blocks.
- The offset companion file that binds these field masks to register addresses is not in this chunk.
- The runtime helpers that program these fields, including OPTC timing, CRC, interrupt, GSL, DRR, and update-lock code, are outside this generated header slice.
