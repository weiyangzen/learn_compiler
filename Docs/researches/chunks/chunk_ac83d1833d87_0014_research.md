# Chunk Research: chunk_ac83d1833d87_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 32159-34620

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register field header slice. It contains preprocessor constants only: 2,143 `#define` entries in the requested line range, split into 1,071 `__SHIFT` definitions and 1,072 `_MASK` definitions. There are no functions, structs, enums, or executable statements in this range.

The chunk starts mid-register at the tail of `OTG1_OTG_TRIGA_CNTL`, covers the rest of the `OTG1` timing-generator field masks, covers complete `OTG2` and `OTG3` timing-generator sections, then enters shared OPTC misc and OPTC perfmon register fields. The final line is the first field of `DC_PERFMON15_PERFMON_CNTL2`, so that register continues in the next chunk.

## APIs And Exported Macro Surface

The public surface is the macro namespace consumed by DCN 3.1.4 display code after including the matching offset header:

- `OTG1_*`, `OTG2_*`, and `OTG3_*` field macros for timing-generator programming.
- Shared OPTC misc field macros under `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- OPTC performance-monitor field macros beginning with `DC_PERFMON15_PERFCOUNTER_CNTL`, `DC_PERFMON15_PERFCOUNTER_CNTL2`, `DC_PERFMON15_PERFCOUNTER_STATE`, `DC_PERFMON15_PERFMON_CNTL`, and the start of `DC_PERFMON15_PERFMON_CNTL2`.

Each register field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask.

These macros are intended to be used by higher-level helper macros such as `FD_MASK`, `FD_SHIFT`, `SF`, or DCN register-list initializers. The direct include sites visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, each paired with `dcn_3_1_4_offset.h`.

## Register Areas Covered

The `OTG1` part begins at line 32159 after prior-chunk definitions for `OTG1_OTG_TRIGA_CNTL`. It then covers timing trigger, force-count, flow control, stereo, master enable, interlace, readback, status counters, snapshots, interrupts, update locks, vertical interrupts, CRC windows/data, static-screen detection, 3D structure control, global swap lock, master update, clock control, dynamic refresh rate, DSC start position, pipe update status, and spare register fields.

`OTG2` starts at line 32853 with address block `dce_dc_optc_otg2_dispdec` and includes a complete per-instance timing-generator field set. This starts at basic horizontal/vertical timing registers (`OTG2_OTG_H_TOTAL`, blanking, sync, vertical total min/max/mid/control) and continues through the same trigger/status/interrupt/CRC/GSL/DRR/DSC/pipe-update/spare pattern used for `OTG1`.

`OTG3` starts at line 33656 with address block `dce_dc_optc_otg3_dispdec` and repeats the same complete per-instance field pattern through `OTG3_OTG_SPARE_REGISTER` at line 34454.

The shared OPTC misc block starts at line 34459. It defines source selection for global swap lock readiness and timing sync, OPTC clock gating/test clock controls, ODM memory power force/disable/status fields for memory slices 0-7, and a small misc spare register.

The OPTC DC perfmon block starts at line 34538. It defines counter control, counter-control extension, eight counter state selectors packed into one register, perfmon state/report/interrupt control, and begins `DC_PERFMON15_PERFMON_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time macro expansion:

1. DCN 3.1.4 implementation files include `dcn_3_1_4_offset.h` for register addresses and this header for bit layout.
2. Register-list and field-list macros in display code reference symbolic register/field names.
3. Preprocessor concatenation resolves those references to the `__SHIFT` and `_MASK` constants in this header.
4. Runtime register helpers use those constants to read, write, mask, shift, and update MMIO register fields.

For the OTG fields, downstream runtime behavior includes timing generator enable/disable, vblank/vline interrupt programming, CRC collection, update locking, dynamic refresh-rate updates, global swap lock synchronization, and display pipe update-status polling. Those behaviors are not implemented here; this chunk only supplies the bit encodings.

## State Represented

The macros describe hardware state rather than C state. Notable state groups include:

- Timing generator configuration: horizontal/vertical totals, blank intervals, sync locations, interlace/stereo controls, master enable, output mux, and count modes.
- Trigger and flow-control state: TRIGA/TRIGB source selection, polarity, input status, occurrence flags, manual trigger bits, force-count-now controls, and manual flow-control bits.
- Status/readback state: vblank/hblank/active/sync indicators, current frame/vf/hv counters, pixel-data readback, snapshot positions, pipe update pending flags, and global sync status.
- Interrupt state: vstartup, vupdate, vertical interrupt lines 0-2, CRC interrupt enables/status/clears, DRR timing events, and nominal-vsync events.
- CRC state: CRC source selection, continuous/field/window modes, window coordinates, data readbacks, and output signature masks.
- Global synchronization and update state: update locks, double-buffer controls, global swap lock controls/windows, master update lock/mode, and global control registers.
- Power and clock state: OTG clock gating status/control, OPTC clock-control fields, and ODM memory power force/disable/status bits.
- Performance-monitor state: event select, increment mode, run-enable mode, counter active/off/int bits, counter state selectors, report count, counter-off interrupt state, and run-enable start/stop selectors.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It is guarded by `_dcn_3_1_4_SH_MASK_HEADER`, declared near the top of the file outside this chunk.
- The numeric register offsets and base-index macros live in `dcn_3_1_4_offset.h`; these masks are only useful when paired with those offsets.
- The display code depends on stable macro names. Macro-generation helpers in `dcn314_resource.c` and DMUB code use preprocessor token concatenation, so renaming or omitting a field can break builds even if no direct textual reference to a fully expanded macro appears in `rg`.
- IRQ source mapping in `irq_service_dcn314.c` ties vertical interrupt sources such as `OTG1/2/3_VERTICAL_INTERRUPT0_CONTROL` to DAL IRQ sources; this chunk supplies field masks for programming/acknowledging those registers, while IV source IDs live elsewhere.

## Risks And Edge Cases

The largest risk is register-definition drift. These constants must match the DCN 3.1.4 hardware specification and the companion offset header exactly. A wrong mask or shift may compile cleanly but program the wrong hardware bits.

Chunk boundaries cut through logical registers. This chunk begins with only the final two masks for `OTG1_OTG_TRIGA_CNTL`; the corresponding earlier shift/mask fields are in the previous chunk. It also ends after only `DC_PERFMON15_PERFMON_CNTL2__PERFMON_CNTOFF_INT_TYPE__SHIFT`; the rest of that register's fields and masks are in the next chunk. Any merged report must avoid treating those boundary registers as incomplete in the original file.

Many fields are write-one-to-clear or status/control pairs by naming convention, including `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, and `*_OCCURRED`. This header does not encode access semantics, so downstream code must know whether a mask is safe for read-modify-write or requires special write behavior.

The OTG1/OTG2/OTG3 sections are highly repetitive. Copy-generation errors can be hard to spot because a wrong instance prefix or stale field value may still look syntactically consistent.

Some macro names contain repeated words such as `PERFCOUNTER_OFF_MASK_MASK`; this appears to follow register-field naming convention rather than a C typo. Consumers must use the exact generated names.

## Unresolved Cross-Chunk References

The prior chunk contains the beginning of `OTG1_OTG_TRIGA_CNTL` and earlier `OTG1` timing fields such as horizontal/vertical total and sync definitions. This chunk only sees the end of that register and later `OTG1` fields.

The next chunk continues `DC_PERFMON15_PERFMON_CNTL2` with additional shifts and masks, then proceeds into subsequent DCN register blocks. This chunk cannot fully describe the complete `DC_PERFMON15` perfmon value/readback surface because `DC_PERFMON15_PERFMON_CVALUE_INT_MISC`, low/high value registers, and any following block definitions are outside the requested range.

The actual runtime consumers of every individual field are distributed through generated register-table macros and DCN helper code outside this header. This chunk identifies include-level dependencies, but a complete field-by-field usage map requires cross-referencing `dcn314_optc`, IRQ programming helpers, perfmon support, and common DCN register access macros across other chunks/files.
