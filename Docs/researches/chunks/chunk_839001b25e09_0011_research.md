# Chunk Research: chunk_839001b25e09_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 25272-27737

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header segment. It exports preprocessor constants for register bitfield packing; it does not define functions, structs, enums, runtime branches, loops, storage, or direct register I/O.

The range starts on the trailing mask for `OTG1_OTG_V_TOTAL_MAX`, whose comment and shift definition are in the previous chunk. It then covers the remainder of the `OTG1` timing-generator field set, the complete visible `OTG2` and `OTG3` timing-generator field sets, a small `dcn_dc_optc_optc_misc_dispdec` block, and the start of the `HPD0` hot-plug-detect status block. The slice contains 2,143 `#define` lines: 1,071 `__SHIFT` constants and 1,072 `_MASK` constants, with the extra mask caused by the chunk opening mid-register.

## API Surface

The exported API is the macro naming contract used by AMDGPU display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible register families and line anchors:

- `OTG1_*` from line 25272 through line 26036: remaining output timing generator 1 field definitions, including vertical total/DRR controls, vertical blank/sync, trigger A/B, force-count, flow control, stereo, interlace, pixel readback, status counters, snapshot, interrupts, update locks, vertical interrupts, CRC windows/data, static-screen, 3D structure, GSL, master-update/global-update, clock, vstartup/vupdate/vready, DSC start, pipe update status, and spare register fields.
- `dcn_dc_optc_otg2_dispdec` from line 26039 through line 26839: `OTG2_*` field definitions for the same timing-generator surface as OTG1, starting at horizontal total and ending at spare register.
- `dcn_dc_optc_otg3_dispdec` from line 26842 through line 27642: `OTG3_*` field definitions for the same timing-generator surface as OTG2, starting at horizontal total and ending at spare register.
- `dcn_dc_optc_optc_misc_dispdec` from line 27645 through line 27721: shared OPTC/GSL/ODM misc fields, including `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `dcn_dc_dio_hpd0_dispdec` starts at line 27724: the chunk includes only `HPD0_DC_HPD_INT_STATUS` shifts and masks for HPD interrupt status, live/delayed sense, RX interrupt status, and connect/disconnect toggle-filter timer values.

These macros are intended to pair with register address macros from the corresponding DCN 3.2.0 offset header, `dcn_3_2_0_offset.h`. Higher-level DCN code commonly feeds the register name and field name into helper macros such as `SF(...)`, `REG_SET_*`, `REG_UPDATE_*`, and `REG_GET_*`, which depend on these exact shift/mask names.

## Control Flow

There is no software control flow in this chunk. The only ordering implied by the file is hardware-register grouping.

The implied consumer flow is:

1. Build an OTG register table for each timing-generator instance by combining `OTG1`, `OTG2`, or `OTG3` register addresses with matching field shift/mask constants.
2. Program horizontal and vertical timing, dynamic refresh-rate bounds, trigger sources, stereo/interlace behavior, master enable, and update-lock behavior through packed register writes.
3. Read status fields for blanking/active/sync phases, counters, frame/vf/hv positions, stereo state, global sync, update locks, DRR timing events, CRC data, and pending pipe updates.
4. Configure shared OPTC misc state for GSL source routing, clock gating/test clock selection, and ODM memory power control/status.
5. Use the HPD0 status fields to decode hot-plug and AUX/RX interrupt status; control/enable fields for HPD0 continue in the next chunk.

The register access mechanics are outside this file. Callers must shift source values by `__SHIFT`, apply `_MASK`, and use AMD display register helpers to read or write hardware registers.

## State Represented

The OTG timing state includes horizontal/vertical totals, blanking and sync intervals, vertical-total min/max/mid DRR controls, force-lock and event-period bits, trigger A/B source/pipe/polarity/edge/frequency/delay/clear state, force-count-now state, flow-control source and polarity, master-enable state, and interlace/stereo state.

The OTG status and synchronization state includes live vblank/hblank/active/sync bits, current vertical/horizontal counts, nominal vertical position, frame/vf/hv counters, count reset/control fields, manual/automatic force-vsync-next-line state, GSL gap/status/control/window fields, global sync status, vstartup/vupdate/vready timing, update-lock state, double-buffer update pending bits, global update controls, master update lock selection, vupdate keepout, manual trigger/flow control, and pipe update pending bits.

The OTG diagnostics state includes pixel readback, snapshot status/control/position/frame count, vertical interrupt 0/1/2 position/control, CRC enable/mode/source/pending fields, CRC window A/B geometry for CRC0 and CRC1, CRC data readback for CRC0 through CRC3, CRC signature masks, static-screen event/frame-count fields, DSC start position, and spare registers.

The shared OPTC misc state includes GSL ready/timing-sync source selection, OPTC display-clock gating and test-clock fields, eight ODM memory power force/disable pairs, unassigned/vblank ODM power modes, eight ODM memory power state fields, and an 8-bit OPTC misc spare field.

The HPD0 state visible in this chunk includes latched HPD interrupt status, raw HPD sense, delayed HPD sense, HPD RX interrupt status, and connect/disconnect toggle-filter timer values.

## Dependencies

This header is included by DCN32 display components such as DMUB support, clock manager, IRQ service, resource setup, GPIO factory/translation, and `amdgpu/gmc_v11_0.c`. The chunk's field macros are not independently useful without:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` for matching register addresses and instance offsets.
- DC register helper infrastructure that maps `reg__field` names to packed shifts/masks.
- OPTC/timing-generator code, especially DCN32 OPTC register lists, which use matching OTG field names through `SF(...)` tables.
- IRQ/GPIO/HPD code for interpreting `HPD0_DC_HPD_INT_STATUS` and the HPD control registers that follow after this chunk.

## Risks

- Hardware ABI sensitivity: a wrong shift or mask silently packs values into the wrong bits, which can corrupt timing generation, DRR behavior, trigger routing, update locks, CRC capture, ODM memory power, or HPD interrupt interpretation.
- Repetition risk: `OTG1`, `OTG2`, and `OTG3` are near-copy register families. Manual edits are prone to wrong instance prefixes, missing fields, or copied masks that no longer match the field name.
- Boundary incompleteness: this chunk starts with a mask whose shift/comment are in the prior chunk and ends after the HPD0 status masks while HPD0 interrupt control, enable, timer, fast-training, and filter-control fields continue in the next chunk.
- Access-semantics ambiguity: names such as `*_ACK`, `*_CLEAR`, `*_STATUS`, `*_OCCURRED`, `*_UPDATE_PENDING`, and power-state fields imply read/clear/write-one or hardware-latched behavior, but this generated header does not document those rules.
- Packed-width risk: many fields are narrow or full-width packed values, including 11/15-bit timing counts, 16-bit line/X/Y fields, 24-bit frame counts, 32-bit DTO values, 8-bit HPD timer fields, and high-bit control flags. Callers must validate values before packing.
- Cross-version drift: similar DCN headers have related but not identical fields. Copying field tables between DCN generations can compile while programming the wrong hardware layout.

## Unresolved Cross-Chunk References

- Lines before 25272 contain the `OTG1_OTG_V_TOTAL_MAX` comment and `__SHIFT` definition, plus earlier OTG1 horizontal timing and vertical-total base registers.
- Lines after 27737 contain the rest of HPD0: interrupt control, HPD control/timers, fast-train control, and toggle-filter control.
- Other chunks for this file define OTG0 and later HPD/AUX/DIO/display blocks needed for the full DCN 3.2.0 register map.
- Register reset values, legal enum values, timing/update sequencing, and read/write/clear semantics are not visible in this generated shift/mask header and must be recovered from driver logic or hardware documentation.
