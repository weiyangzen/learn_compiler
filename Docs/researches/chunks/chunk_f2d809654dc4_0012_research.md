# Chunk Research: chunk_f2d809654dc4_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 27742-30211

## Scope

This chunk is a generated-style slice of the AMD DCN 4.1.0 shift/mask register header. It defines preprocessor constants for bit positions and bit masks in OTG/OPTC timing-generator registers. There are no functions, structs, enums, global variables, conditionals, or executable statements in this range.

The visible range contains 1,062 `__SHIFT` macros and 1,074 `_MASK` macros. The mismatch is expected from chunk boundaries: the chunk begins with the mask half of `OTG1_OTG_TRIGA_CNTL`, whose shift macros are immediately before line 27742. The chunk ends cleanly at `OTG3_OTG_M_CONST_DTO0`.

The range starts inside the OTG1 block, completes the rest of OTG1, contains the full `dcn_dcec_optc_otg2_dispdec` address block, and contains the start through most of the `dcn_dcec_optc_otg3_dispdec` address block. OTG3 continues after this chunk with `OTG3_OTG_M_CONST_DTO1`, request/update/P-state/spare registers, and later register families.

## APIs And Data Defined

The exported API is a set of C preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`: right-shift amount for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field in the register value.

Consumers combine these with register offsets from the matching DCN 4.1.0 offset header and AMD display register helper macros to read, write, update, and poll individual hardware fields.

Major visible register families:

- Partial OTG1 trigger tail: `OTG1_OTG_TRIGA_CNTL` masks are present at the first lines, while its shift definitions are before the chunk. The complete `OTG1_OTG_TRIGA_MANUAL_TRIG` and `OTG1_OTG_TRIGB_*` definitions are visible.
- OTG1 timing and status control: force-count-now, flow control, master enable, output mux, DLPC resync snapshot, interlace controls/status, pixel readback, blank/active/sync status, current horizontal/vertical counters, frame/VF/HV counters, count reset/control, and manual force-vsync fields.
- OTG1 stereo and snapshot fields: stereo current eye, sync output/select, eye flag, force-next-eye pending, stereo-control line/polarity/enable fields, snapshot trigger/source/status/count fields, and snapshot position/frame fields.
- OTG1 interrupt and update fields: general OTG interrupt enable/status/clear/type fields, update lock, double-buffer point selection, master enable, three vertical interrupt position/control groups, and global sync/update/ready status fields.
- OTG1 CRC fields: CRC enable/control/select/pending bits, CRC0/CRC1 window A/B X/Y controls, CRC0-CRC3 readback data fields, CRC signature red/green/blue/control masks, and readback versions of the CRC window controls.
- OTG1 static screen, 3D, GSL, and global update fields: static-screen events, debounce, frame counters, 3D structure enable/force/current fields, GSL vsync gaps, master update mode, clock control, startup/update/ready parameters, master update lock, GSL control/window registers, VUPDATE keepout, and global control0-4 fields.
- OTG1 DRR and DTO tail: DRR timing interrupt status, V-total reach range/change limit, trigger window, average-frame state, V-total/VCOUNT last-used fields, M-const DTO phase/modulo, request control, pipe update status, P-state keepout/unblank/allow-width fields, and spare register.
- Complete OTG2 address block: line 28505 introduces `dcn_dcec_optc_otg2_dispdec`; OTG2 repeats the OTG timing, trigger, status, stereo, interrupt, CRC, static screen, 3D, GSL, global update, DRR, DTO, request, pipe update, P-state, and spare-register field definitions with `OTG2_` prefixes.
- Partial OTG3 address block: line 29373 introduces `dcn_dcec_optc_otg3_dispdec`; OTG3 repeats the same register pattern from H/V timing through `OTG3_OTG_M_CONST_DTO0`. The rest of the OTG3 tail is outside the requested range.

Common field patterns in this chunk include:

- Coordinate and timing ranges packed as low/high halves, typically `*_START` at shift `0x0` with mask `0x00007FFF` or `0x0000FFFF`, and `*_END` or upper values at shift `0x10` with mask `0x7FFF0000`, `0x03FF0000`, or `0xFFFF0000`.
- Event/interrupt control fields grouped as enable, type, occurred/status, clear, and mask bits.
- Write/control bits in high positions such as clear bits at shift `0x14`, trigger clear bits at `0x1f`, update-lock enables at `0x1f`, and status bits at `0x18` through `0x1f`.
- Repeated per-instance naming where OTG1, OTG2, and OTG3 field layouts are largely identical.

## Control Flow

There is no runtime control flow. The file segment has no preprocessor branching in the requested range.

The only ordering is generated register-map order:

1. Continue an already-open OTG1 block at the mask half of `OTG1_OTG_TRIGA_CNTL`.
2. Finish OTG1 trigger, timing, status, stereo, snapshot, interrupt, CRC, static-screen, GSL/global, DRR, DTO, request, pipe update, P-state, and spare definitions.
3. Define the full OTG2 address block in the same conceptual order.
4. Define the OTG3 address block through `OTG3_OTG_M_CONST_DTO0`.

Runtime sequencing, such as when to lock updates, clear events, poll status bits, enable interrupts, program DRR, or capture CRCs, is implemented by AMD display driver consumers outside this header.

## State And Data Effects

This chunk has no direct state effects. It does not access MMIO, allocate memory, mutate driver state, take locks, or issue hardware commands.

The macros indirectly affect display hardware state when included by driver code that programs OPTC/OTG registers. Incorrect values here would affect:

- Stream timing generation, blanking, sync, interlace, stereo, and 3D signaling for OTG1-OTG3.
- Trigger routing and manual trigger behavior for TRIGA/TRIGB paths.
- Interrupt delivery and clear/status handling for vertical interrupts, global sync events, vstartup, vupdate, vready, and DRR timing events.
- CRC capture windows, selected CRC sources, one-shot/continuous capture behavior, and CRC readback values.
- Global swaplock/genlock-style GSL coordination, master update locks, double-buffer update points, and VUPDATE keepout behavior.
- DRR V-total range, V-total change limits, trigger windows, last-used counters, and DTO phase/modulo programming.
- P-state keepout and unblank handling for OTG1/OTG2, with the OTG3 tail continuing outside this chunk.

Because this file exposes masks and shifts only, it must remain synchronized with the corresponding register-offset header and with consumer register tables that map logical timing-generator instances to `OTG1_`, `OTG2_`, or `OTG3_` macros.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies the matching register offsets and base indices for these bitfield layouts.
- AMD display code includes DCN ASIC headers through generated register lists and register helper layers. Those helpers expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- OTG/OPTC implementation code in the AMD DC display stack uses these fields to program timing generators, update locks, global sync, CRC capture, DRR, interrupts, and pipe update status.
- The macro values depend on AMD's hardware register database. This source chunk alone cannot prove field access type, reset value, reserved-bit behavior, or legal enum values.
- The comments marking `addressBlock: dcn_dcec_optc_otg2_dispdec` and `addressBlock: dcn_dcec_optc_otg3_dispdec` show generated address-block boundaries, but the actual base addresses live in the offset/header and SOC register-access infrastructure.

## Risks And Invariants

- Boundary risk: line 27742 starts with `OTG1_OTG_TRIGA_CNTL` mask definitions. The paired `OTG1_OTG_TRIGA_CNTL__*__SHIFT` macros are before this chunk, so tools processing only this range will see masks without shifts for that register.
- Boundary risk: the OTG3 block is incomplete. This chunk stops after `OTG3_OTG_M_CONST_DTO0`; the matching `OTG3_OTG_M_CONST_DTO1`, request control, pipe update status, P-state, spare register, and any following blocks are after line 30211.
- The shift/mask pairs are a generated-header invariant. Most visible fields have both a `__SHIFT` and `_MASK` macro in the chunk; exceptions should be explained by chunk boundaries or by field names that intentionally include `MASK` as part of the register/field name.
- OTG1, OTG2, and OTG3 are highly repetitive. A single wrong instance prefix, bit shift, or mask can be difficult to spot by review and could route software to the wrong timing-generator field.
- Event clear fields, status fields, interrupt enable/type fields, and mask fields are adjacent and similarly named. Consumer code must distinguish write-one-to-clear style fields from read-only status and interrupt-mask controls using hardware documentation or established register helpers.
- Wide masks such as `0xFFFFFFFFL`, high-bit enables such as `0x80000000L`, and packed coordinate masks require consumers to preserve unrelated bits when updating a single field.
- Several names contain historical or generated spelling quirks, such as `OTG_DRR_CONTOL2`. Consumers must use the generated spelling exactly; "fixing" it locally would break macro lookup unless all generated tables are updated.
- Field widths alone do not encode valid value ranges or sequencing. For example, DRR, CRC, GSL, stereo, and master-update-lock programming likely requires ordering constraints that are not represented in this header.

## Unresolved Cross-Chunk References

- `OTG1_OTG_TRIGA_CNTL` shift definitions and the beginning of the OTG1 address block are before line 27742.
- The register offset macros for all fields in this chunk are outside this file, primarily in the matching DCN 4.1.0 offset header.
- The rest of `dcn_dcec_optc_otg3_dispdec` follows line 30211, starting with `OTG3_OTG_M_CONST_DTO1` and continuing through request/update/P-state/spare definitions analogous to OTG1 and OTG2.
- Earlier and later chunks are needed to confirm whether OTG0 and additional OTG instances have the same generated field layout.
- Consumer code and hardware documentation are needed to resolve access direction, reset values, enum meanings, write-one-to-clear behavior, polling requirements, and update-lock sequencing for the visible bitfields.
