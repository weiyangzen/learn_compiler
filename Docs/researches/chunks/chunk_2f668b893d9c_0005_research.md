# Chunk Research: chunk_2f668b893d9c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 9833-12387

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header segment. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for display-core hardware registers. It defines no C types, functions, storage, or executable statements.

The range starts inside the DCHUBBUB VM/local-memory and SDPIF section, then covers DCHUBBUB return-path, VM request, and perfmon register fields. It then covers HUBP, HUBPREQ, HUBPRET, cursor, and per-pipe perfmon fields for pipe 0 and most of the matching pipe 1 block. The chunk ends partway through `CURSOR0_1_DMDATA_STATUS`, before the corresponding mask constants and following cursor/perfmon blocks.

## APIs And Data Defined

- The public API surface is the macro namespace exported by this header. Consumers include other AMD display driver headers and C files that build register descriptors, compose register writes, decode status values, or use generated `REG_FIELD`/`SHIFT`/`MASK` style helpers.
- Initial lines finish prior VM/SDPIF definitions: `DCN_VM_LOCAL_HBM_ADDRESS_END`, `DCN_VM_LOCAL_HBM_ADDRESS_LOCK_CNTL`, `DCHUBBUB_SDPIF_PIPE_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_DMDATA_SEC_LVL`, `DCHUBBUB_SDPIF_MEM_PWR_CTRL`, and `DCHUBBUB_SDPIF_MEM_PWR_STATUS`.
- The DCHUBBUB return-path block defines DCC config constants `DCHUBBUB_RET_PATH_DCC_CFG*`, return-path memory power control/status, CRC control and CRC value registers, DCC statistic control/counters, compbuf and DET sizing controls, DCHUBBUB memory power modes/status, and reserved compbuf space.
- The VM request interface block defines 16 repeated DCN VM context groups, `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`. Each context has enable/page-table-depth fields and page-table base/start/end address high/low fields. The block also defines default address, fault control/status, and fault address macros.
- The DC perfmon block for DCHUBBUB defines `DC_PERFMON6_*` perf counter control, counter state, perfmon control, interrupt/misc, compare value, high, and low fields.
- The pipe 0 HUBP block defines `HUBP0_*` surface format, address tiling, primary/secondary viewport dimensions, request-size configuration, HUBP control/status bits, clock control, VMPG, debug, and measurement-window fields.
- The pipe 0 HUBPREQ block defines `HUBPREQ0_*` pitch, VMID, surface/meta address pairs, flip control and interrupt status, surface in-use addresses, expansion mode, TTU/QoS controls for surfaces and cursors, DMDATA VM control, system aperture and TLB controls, blank/destination geometry, prefetch, vblank, flip, nominal, per-line delivery, cursor settings, reference-frequency conversion, DRQ limit, and memory power control/status fields.
- The pipe 0 HUBPRET block defines `HUBPRET0_*` return-path control, memory power control/status, read-line controls, interrupt masks/types/clear/status fields, read-line values, and read-line status bits.
- The pipe 0 cursor block defines `CURSOR0_0_*` cursor enable/mode/address/size/position/hot-spot/stereo/destination-offset fields, cursor memory power fields, and DMDATA address/control/QoS/status/software-data fields.
- The pipe 0 perfmon block defines `DC_PERFMON7_*` fields with the same shape as `DC_PERFMON6_*`.
- The pipe 1 HUBP, HUBPREQ, and HUBPRET blocks define the corresponding `HUBP1_*`, `HUBPREQ1_*`, and `HUBPRET1_*` fields. Their structure mirrors pipe 0, with macro prefixes changed from `0` to `1`.
- The pipe 1 cursor block begins at `CURSOR0_1_*` and reaches the shift constants for `CURSOR0_1_DMDATA_STATUS` inside this range.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is indirect and happens in consumers that include this header:

1. Driver code selects a register by address from companion generated address headers or register tables.
2. It uses these `__SHIFT` and `__MASK` macros to pack bitfield values into a 32-bit register write, usually through AMD display register helper macros.
3. It reads status registers and decodes fields using the same mask/shift pairs.
4. Hardware-side state machines then execute the requested behavior: VM translation, page-table walking, DCC statistics, CRC collection, flip sequencing, TTU/prefetch decisions, HUBP blank/reset/underflow handling, cursor fetch and DMDATA handling, memory power transitions, interrupt assertion/clear, or perfmon counting.

Repeated pipe blocks imply table-driven or macro-expanded consumer code. Pipe 0 and pipe 1 register fields are intentionally parallel so shared HUBP/HUBPREQ/HUBPRET/cursor routines can bind to different per-instance register lists.

## State And Data Effects

- These macros have no storage and mutate no software state by themselves.
- When used for register writes, they affect hardware state in several domains:
  - VM translation state: context enable, page-table depth, base/start/end bounds, default address, system aperture, TLB controls, and DMDATA VM attributes.
  - Display fetch state: surface format, tiling, pitch, viewport, address/meta-address, flip timing, in-use tracking, TTU/QoS, prefetch, vblank, nominal, and per-line delivery programming.
  - Pipe/HUBP state: blanking, outstanding-request status, soft reset, VTG selection, timeout and underflow reporting/clearing, clock gating, and measurement windows.
  - Return-path state: DCC configuration, CRC source and values, DCC counters, read-line interrupts/status, and return-path crossbar/buffer settings.
  - Power state: DCHUBBUB, SDPIF, compbuf, DET, HUBPREQ, HUBPRET, cursor/CROB, DMROB, and PIXCDC memory power force/disable/low-power/status fields.
  - Diagnostics: perfmon counter control/state/value fields, debug fields, fault status/address fields, CRC readbacks, and interrupt status bits.
- Several fields are write-one-to-clear or status/clear pairs by naming convention, including underflow clear, timeout clear, flip interrupt clear, read-line interrupt clear, DMDATA underflow clear, and fault status clear fields. Correct read-modify-write behavior is determined by external code and hardware semantics, not by this header.

## Dependencies

- This header depends on companion generated DCN 3.1.6 register address headers for actual register offsets. The macros here only describe bit positions within registers.
- It depends on AMD display driver register helper conventions that expect macro names in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Higher-level dependencies are the DCN DCHUBBUB, VM request, HUBP, HUBPREQ, HUBPRET, cursor, and DC perfmon hardware blocks. The macro names are tightly coupled to those hardware register specifications.
- Pipe 0 and pipe 1 blocks depend on adjacent chunks for the complete multi-pipe family. This chunk starts after earlier global DCHUBBUB fields and ends before later pipe 1 completion and pipe 2 blocks.
- Consumers must use integer types wide enough for masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and high-bit masks such as `0x80000000L`.

## Risks And Invariants

- The main invariant is exact hardware-spec alignment. A wrong bit shift or mask silently produces incorrect MMIO programming or incorrect status decoding.
- Mask/shift pairs must stay paired. Many fields are adjacent packed fields; for example viewport coordinates, address high/low parts, TTU parameters, perfmon controls, memory power modes, and interrupt status groups rely on non-overlapping masks matching their shifts.
- Repeated pipe blocks must remain structurally parallel. Divergence between `HUBP0` and `HUBP1`, `HUBPREQ0` and `HUBPREQ1`, or `HUBPRET0` and `HUBPRET1` may be intentional hardware variation, but accidental edits would be difficult to detect from C syntax alone.
- Address and mask chunks are separate. A correct mask with a wrong companion register address, or vice versa, would still compile but target the wrong hardware field.
- Status and clear fields are risky in read-modify-write paths. Accidentally preserving or writing a clear bit can acknowledge an interrupt, clear a fault, or clear an underflow/status condition.
- Power-control fields can affect clock/memory gating and low-power transitions. Bad values may cause hangs, underflows, missed wakeups, or invalid status polling.
- VM and address fields are security- and stability-sensitive. Incorrect VMID, page-table, TMZ, aperture, or DMDATA VM fields can cause faults, display corruption, or inappropriate memory access.
- The chunk boundaries are not semantic boundaries. The first definitions continue a section begun before line 9833, and the final `CURSOR0_1_DMDATA_STATUS` register is incomplete inside the requested range.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier DCHUBBUB VM, force-IO, local HBM start, and address-block context leading into line 9833.
- The following chunk contains the remaining `CURSOR0_1_DMDATA_STATUS` mask constants, `CURSOR0_1_DMDATA_SW_*` definitions, `DC_PERFMON8_*`, and later pipe blocks beginning with HUBP2.
- Companion register-offset definitions for all names in this chunk are outside this file or outside this requested slice, so this report cannot verify the numeric MMIO addresses.
- The actual C users that program these fields are outside the range. This chunk does not reveal which fields are read-only, write-only, sticky, write-one-to-clear, or protected by sequencing requirements beyond what the field names imply.
- Hardware reset values, legal enumerated values for multi-bit fields, and programming-order constraints are not encoded in these mask macros.
