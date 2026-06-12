# Chunk Research: chunk_15397d8795cb_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 17027-19545

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register field shift/mask header segment. It contains preprocessor constants and address-block comments only; it defines no C functions, structs, enums, variables, or executable statements.

The range starts in the middle of the DCN VM context register family, at `DCN_VM_CONTEXT10_PAGE_TABLE_START_ADDR_HI32`, then covers the tail of DCN VM context/default/fault fields and the first three display hub pipe instances. It includes complete `HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, `DC_PERFMON6`, `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `DC_PERFMON7`, and `HUBP2` groups, plus the beginning of `HUBPREQ2` through part of `HUBPREQ2_DCN_DMDATA_VM_CNTL`.

## APIs And Data Defined

The chunk defines the public macro surface used by AMD display register-access code:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The visible register groups are:

- `DCN_VM_CONTEXT10` through `DCN_VM_CONTEXT15`: page-table start/end fields for context 10 and full control/base/start/end field sets for contexts 11-15. Page-directory/base and logical-page-number fields split high and low address words; context control exposes page-table depth and block size.
- `DCN_VM_DEFAULT_ADDR_*` and `DCN_VM_FAULT_*`: default VM address, SPA/snoop flags, fault control, fault status, and fault address fields.
- `HUBP0_*`, `HUBP1_*`, and `HUBP2_*`: hub pipe surface configuration, address and tiling layout, primary/secondary viewport start and dimension, request-size configuration, hub pipe control/status, clock gating/status, VMPG configuration, debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ0_*` and `HUBPREQ1_*`: surface pitch, VMID, primary/secondary surface and meta-surface addresses for luma/chroma planes, surface TMZ/DCC control, flip control and flip interrupts, in-use and earliest-in-use readback, expansion modes, TTU/QoS controls, DMDATA VM status, VM aperture/TLB control, blank/destination/prefetch/timing parameters, cursor request settings, memory power controls/status, and late flip/vblank parameter extensions.
- `HUBPREQ2_*`: same repeated hub request schema as instances 0 and 1 from pitch/address/control fields through `HUBPREQ2_DCN_DMDATA_VM_CNTL`; the requested range ends before the final `DMDATA_VM_DONE_MASK` and before the later aperture, TLB, blank, destination, prefetch, and memory-power fields for instance 2.
- `HUBPRET0_*` and `HUBPRET1_*`: hub return control, memory power control/status, read-line controls, read-line values/status, and interrupt fields.
- `CURSOR0_0_*` and `CURSOR0_1_*`: cursor enable/mode/pitch/size/position/hotspot/stereo/address, cursor memory power state, and DMDATA address/control/QoS/status/software data fields for two cursor instances.
- `DC_PERFMON6_*` and `DC_PERFMON7_*`: performance counter control, counter source selection, counter state, perfmon enable/clear/start/stop, current-value interrupt configuration/status, and high/low value fields.

These constants are not standalone hardware addresses. They are intended to be combined with the matching DCN 3.1.4 offset definitions from `dcn_3_1_4_offset.h` and with display register helper macros such as `HUBP_SF(...)` that populate per-block register field tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual macro definition order, grouped by generated register block comments.

The constants imply external hardware programming flows:

- VM setup code writes context page-table controls and base/start/end logical page registers, then uses fault-control and fault-status fields to enable, clear, and inspect DCN VM faults.
- Hub pipe setup code programs format, rotation, mirroring, tiling, viewport dimensions, request sizes, and hub pipe control bits before enabling scanout or performing surface flips.
- Hub request programming writes addresses, pitches, VMID, DCC/TMZ metadata, TTU/QoS, prefetch, vblank, flip, and nominal delivery parameters; flip status/interrupt fields allow consumers to wait for or acknowledge surface flips.
- Cursor programming writes cursor surface address, size, position, hotspot, mode, memory power, and associated DMDATA state.
- Performance monitoring code selects event sources, starts/stops counters, clears counters, and reads high/low counter values through the `DC_PERFMON6` and `DC_PERFMON7` fields.

## State And Data Effects

This chunk itself creates no storage and mutates no state. All definitions are compile-time constants.

State effects occur only when external code uses these macros in MMIO read/modify/write operations:

- `*_ENABLE`, `*_SOFT_RESET`, `*_CLEAR`, `*_INTERRUPT_EN`, `*_INT_STATUS`, `*_UNDERFLOW_CLEAR`, and memory-power fields can change live display hardware behavior.
- Surface address, meta address, pitch, tiling, viewport, DCC, TMZ, VMID, and TLB fields control which memory is scanned out and how it is interpreted.
- Flip-control fields such as `SURFACE_UPDATE_LOCK`, `SURFACE_FLIP_TYPE`, `SURFACE_FLIP_PENDING`, GSL, stereo-sync, triple-buffer, and pending-delay fields coordinate double-buffered scanout updates.
- TTU, QoS, prefetch, nominal, vblank, blank-offset, and per-line-delivery fields affect memory-request timing and underflow risk.
- Status/readback fields such as in-use addresses, earliest-in-use addresses, clock-on bits, no-outstanding-request bits, fault status, DMDATA done/fault/late/underflow, and performance counter values expose hardware state; the header does not encode whether reads are latched or whether writes are write-one-to-clear.

## Dependencies

The file is guarded by `_dcn_3_1_4_SH_MASK_HEADER`. This chunk depends on the surrounding generated header for include guards, licensing, and adjacent register definitions.

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`, which supplies the corresponding register offsets and base indices.
- DCN 3.1.4 consumers such as `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, which include both the offset and mask headers.
- AMD display register helper macros and structs outside this chunk, especially hub pipe field-list macros such as `HUBP_SF(...)`, which combine register names and field names with the `__SHIFT`/`_MASK` definitions.
- Sibling ASIC generated headers such as other `dcn_*_sh_mask.h` files, which show the same naming contract across DCN versions but must not be mixed blindly with this DCN 3.1.4 offset set.

No kernel API, allocation primitive, locking primitive, or external library call is declared directly in this range.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. The range begins after `DCN_VM_CONTEXT10_CNTL` and `DCN_VM_CONTEXT10_PAGE_TABLE_BASE_ADDR_*` were already defined, and it ends before `HUBPREQ2_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` plus the rest of the `HUBPREQ2` block.
- Every mask must match its field shift and width. A one-bit error changes MMIO programming silently and can affect display memory addressing, flips, VM fault handling, power control, or interrupt clearing.
- Instance prefixes are part of the API. `HUBP0`/`HUBP1`/`HUBP2`, `HUBPREQ0`/`HUBPREQ1`/`HUBPREQ2`, `HUBPRET0`/`HUBPRET1`, `CURSOR0_0`/`CURSOR0_1`, and `DC_PERFMON6`/`DC_PERFMON7` must remain distinct even when field layouts are repeated.
- The header provides bit locations but not access semantics. Valid enum values, reset values, volatile behavior, sequencing requirements, and write-one-to-clear rules must be supplied by hardware documentation or consumer code.
- Address and field headers must come from the same ASIC register database. Combining these DCN 3.1.4 masks with another DCN version's offsets can target correct-looking field names at wrong addresses.
- Generated macro names are global preprocessor symbols. Duplicate or stale definitions can produce compile-time redefinition diagnostics or harder-to-debug incorrect macro expansion if include ordering changes.

## Unresolved Cross-Chunk References

- The start of the `DCN_VM_CONTEXT10` register set, including its `CNTL` and page-table base address fields, is before this chunk.
- The end of `HUBPREQ2_DCN_DMDATA_VM_CNTL` and the remaining `HUBPREQ2` aperture, TLB, blank, destination, prefetch, vblank, flip, nominal, per-line-delivery, cursor, and memory-power fields are after this chunk.
- Register addresses for every field are in `dcn_3_1_4_offset.h`, outside the requested range.
- The code that consumes these masks for register table initialization and MMIO access is outside the chunk.
- Hardware access details such as enumerated field meanings, reset defaults, update-lock ordering, interrupt clear behavior, and readback latching are not visible in this header segment.
