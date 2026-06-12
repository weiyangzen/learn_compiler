# Chunk Research: chunk_a4b1672afd95_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 27626-30099

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register field shift/mask header. It contains C preprocessor constants for OPTC/OTG timing-generator register bitfields, mostly for OTG0, OTG1, and OTG2, plus the opening few OTG3 timing fields.

The range is data-only. It has no structs, enums, functions, inline helpers, or executable statements. It starts inside the `OTG0_OTG_TRIGA_CNTL` field block, after several `OTG_TRIGA_*__SHIFT` definitions and the first `OTG_TRIGA_SOURCE_SELECT_MASK` line have already appeared. It then completes the remainder of the OTG0 block, covers full repeated `dce_dc_optc_otg1_dispdec` and `dce_dc_optc_otg2_dispdec` address blocks, and ends after the two visible `OTG3_OTG_H_SYNC_A` shift definitions.

## APIs And Data Defined

- The public surface is generated `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `*_SHIFT` values provide the low bit position of a field inside a 32-bit MMIO register.
- `*_MASK` values provide the bit mask for extracting or updating the field.
- This chunk contains 2,135 visible `#define` directives: 1,063 shift macros and 1,072 mask macros across 331 visible register names.
- Visible macro distribution by OTG instance is 651 `OTG0_*` defines, 738 `OTG1_*` defines, 738 `OTG2_*` defines, and 8 `OTG3_*` defines. The lower OTG0 count is expected because the chunk begins mid-OTG0 block; the small OTG3 count is expected because the chunk ends at the start of OTG3.

Major visible register families include:

- OTG trigger and manual trigger controls: `OTG_TRIGA_CNTL`, `OTG_TRIGB_CNTL`, and `OTG_TRIG*_MANUAL_TRIG` fields for source selection, pipe selection, polarity, edge detection, frequency, delay, occurred status, clear bits, and manual trigger bits.
- Timing generator enable/control/status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_STATUS`, position/count registers, frame/VF/HV counters, force-count-now controls, vertical sync force controls, and count reset/count-control fields.
- Horizontal and vertical timing fields for OTG1 and OTG2: totals, blank start/end, sync start/end, sync polarity/mode, timing division controls, and variable vertical total controls.
- Interlace, stereo, 3D, DLPC, snapshot, and pixel readback fields, including current/next field state, stereo eye state, stereo sync output, snapshot position/frame, and readback color components.
- Interrupt fields: generic `OTG_INTERRUPT_CONTROL`, vertical interrupt 0/1/2 positions and enables, global sync status events, VSTARTUP/VUPDATE/VREADY status and clear bits, no-lock update status, and DRR timing interrupt status.
- CRC support: CRC enable/control/select fields, per-window X/Y ranges, CRC data fields for channels 0-3, signature masks, control masks, and readback window fields.
- Static-screen, global swap lock/update lock, double-buffer, global control, GSL windows, VUPDATE keepout, and master update lock fields.
- Dynamic refresh rate and DSC-related fields: DRR range/change/trigger/control registers, M constant DTO phase/modulo, request control, DSC start position, pipe update pending status, and spare registers.

## Control Flow

There is no runtime control flow in this header chunk. The constants are consumed by macro expansion in AMD display code.

The typical consuming flow is:

1. DCN 3.6 code includes `dcn_3_6_0_offset.h` and this matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros use `SF(register, field, __SHIFT)` or `SF(register, field, _MASK)` to paste generated names from this header.
3. The pasted constants initialize field metadata tables such as `struct dcn_optc_shift` and `struct dcn_optc_mask`, or DMUB register masks/shifts.
4. Runtime helpers use those tables in `REG_GET`, `REG_SET`, `REG_UPDATE`, `FD_SHIFT`, and `FD_MASK` style accessors to read, extract, compose, and write MMIO register fields.

This chunk therefore changes behavior indirectly. A wrong shift or mask can make otherwise-correct register access read the wrong status bit, write the wrong control field, fail to clear an interrupt, program the wrong timing count, or corrupt neighboring fields in an OTG register.

## State And Data Effects

- The chunk itself has no mutable state and performs no MMIO reads or writes.
- Its constants become compile-time data used to manipulate hardware state in OTG/OPTC timing generator instances.
- Hardware state affected through consumers includes trigger routing, timing generator master enable, h/v timing, vertical totals and DRR, update locking, global swap lock, GSL timing windows, vertical interrupt delivery, CRC capture, stereo/interlace/3D state, clock gating/status, DSC start timing, and pipe update pending status.
- Status fields and write-one/clear-style fields share the same generated form as ordinary control fields, so consumers must know from the register semantics whether a field is read-only, write-clear, or programmable.
- The repeated OTG0/OTG1/OTG2 shape encodes instance-specific hardware state. The field layouts are mostly identical across instances, but the instance prefix is still part of the API used by token-pasting register table macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and builds DCN 3.6 resource register tables. Its `OPTC_COMMON_MASK_SH_LIST_DCN3_6(__SHIFT)` and `OPTC_COMMON_MASK_SH_LIST_DCN3_6(_MASK)` initializers depend on matching macros in this file.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and initializes DMUB mask/shift tables with `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header with the matching offset header for DCN 3.6 interrupt source setup.
- The paired address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk only supplies bitfield positions and masks, not register offsets.
- OPTC/OTG field consumers are primarily in the shared timing-generator implementation and headers under `sources/linux/drivers/gpu/drm/amd/display/dc/optc/`, especially the DCN 3.x OPTC register-list patterns that reference many `OTG0_*` field names.
- Low-level register manipulation depends on AMD display register helper macros from `reg_helper.h` and related MMIO helper code; those helpers interpret these masks and shifts.

## Risks And Invariants

- Exact numeric fidelity is the core invariant. A one-bit shift or mask error can preserve compilation while silently programming the wrong hardware bits.
- Each usable field normally requires a matching shift/mask pair. This requested range intentionally violates that locally at both boundaries: it begins after several `OTG0_OTG_TRIGA_CNTL` shift definitions and after `OTG_TRIGA_SOURCE_SELECT_MASK`, and it ends before the `OTG3_OTG_H_SYNC_A` masks.
- Token-pasting consumers depend on exact generated names. Renaming `OTG_DRR_CONTOL2` to the correctly spelled `CONTROL2`, changing `OTG_TRIGA`/`OTG_TRIGB`, or altering instance prefixes would break or misdirect consumers even if the numeric constants were unchanged.
- The same field layout is repeated across OTG instances. Copy/paste or generator drift between `OTG0`, `OTG1`, and `OTG2` could compile but make one timing generator behave differently from the others.
- Not all field semantics can be inferred from names. Fields named `CLEAR`, `ACK`, `EVENT_CLEAR`, `INT_STATUS`, and `OCCURRED` likely have side-effect or status semantics in hardware; generic read/modify/write use must preserve neighboring bits and respect hardware clearing rules.
- Masks with wide ranges such as `0xFFFFFFFFL`, `0x7FFF0000L`, and `0x80000000L` must remain 32-bit-register masks. Width/sign assumptions in consumers should not reinterpret the trailing `L` constants as signed field values.
- This is a generated ASIC contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 27626 contain the start of `OTG0_OTG_TRIGA_CNTL`, including its register comment, all visible shift definitions, and `OTG_TRIGA_SOURCE_SELECT_MASK`. Full local pairing for that register requires the previous chunk.
- Lines after 30099 contain the missing `OTG3_OTG_H_SYNC_A` masks and the rest of the `dce_dc_optc_otg3_dispdec` block. The OTG3 section is only opened here.
- The beginning of the full header, include guard, earlier DCN register families, and any generator metadata are outside this chunk.
- The matching offset header is outside this chunk, so absolute MMIO addresses for these field masks cannot be resolved here.
- Runtime field usage is outside this chunk in DCN 3.6 resource, IRQ, DMUB, OPTC/timing-generator, CRC, DRR, and update-lock code. This report can identify the available bitfield constants but cannot prove every field is consumed.
