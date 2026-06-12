# Chunk Research: chunk_fbe957f1121d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 7561-10075

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header for AMD display hardware registers. It is entirely preprocessor data: each register field has a `__SHIFT` macro and a matching `__MASK` macro used by register update helpers and generated register tables.

The range begins in the middle of the `HUBPREQ0_DCN_CUR1_TTU_CNTL0` register field list and continues through the rest of visible `HUBPREQ0` request/timing/status fields. It then covers complete `HUBPRET0`, `CURSOR0_0`, `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `HUBP2`, `HUBPREQ2`, `HUBPRET2`, and `CURSOR0_2` field groups, plus the beginning of `HUBP3`. The range ends in the middle of `HUBP3_DCHUBP_CNTL`, after `HUBP_TIMEOUT_STATUS_MASK`.

## APIs And Data Defined

The public API surface is a set of C preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, inline helpers, or include-guard directives in this slice.

Major visible register families include:

- `HUBPREQ0` continuation: request timing, VM/display metadata status, VM system aperture and L1 TLB controls, blank/prefetch/vblank/flip/nominal DLG parameters, per-line delivery timing, cursor timing adjustment, memory power controls/status, UCLK p-state forcing, and request-status registers.
- `HUBPRET0`, `HUBPRET1`, and `HUBPRET2`: return/readout-side control, read-line windows, vblank/read-line interrupt masks/types/clear/status bits, memory power control/status, and read-line snapshot/status fields.
- `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2`: cursor enable/mode/address/size/position/hotspot/stereo/destination-offset fields, cursor memory power state, display metadata address/control/QoS/status/SW data fields, and HUBP 3D LUT control/address/DLG fields.
- `HUBP1` and `HUBP2`: surface format/tiling/viewport fields, request-size configuration, main HUBP control/status bits, clock gating/status bits, VM page and MALL configuration/status, MCACHE ID configuration, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1` and `HUBPREQ2`: surface pitch, VMID, primary/secondary luma and chroma surface addresses, surface DCC/TMZ control, flip control/interrupt/status, in-use and earliest-in-use address snapshots, TTU/QoS controls, VM controls, DLG timing parameters, memory power controls/status, p-state forcing, and status registers.
- `HUBP3` beginning: surface format/tiling/viewport fields, request-size configuration, and the first part of `DCHUBP_CNTL`.

The repeated instance prefixes are semantically important. For example, `HUBPREQ1_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` and `HUBPREQ2_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` have the same bit layout but target different generated register names and different display pipe instances when paired with offset definitions.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver behavior indirectly through compile-time token pasting and field-update helpers.

Typical consumer flow:

1. DCN 4.1.0 display code includes this header together with the matching offset header.
2. Register-table macros select a register name and paste field names into the generated `__SHIFT` and `_MASK` constants.
3. Helper code composes field values by shifting input values by `__SHIFT`, applying `_MASK`, and writing or updating MMIO registers.
4. Hardware then uses those programmed fields to control HUBP surface fetch, HUBPREQ request generation, HUBPRET read-line/interrupt behavior, cursor fetch, DLG timing, VM translation behavior, MALL behavior, power gating, and status reporting.

Because the file is generated, the visible ordering is not executable control flow, but the ordering mirrors hardware address blocks and repeated pipe instances. That regularity is likely relied on by maintainers and regeneration checks.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants define how consumers read or write bitfields inside MMIO registers.

Hardware state affected by consumers includes:

- Surface fetch state: pixel format, rotation, mirror, alpha-plane enable, tiling mode, swath/chunk/PTE group sizing, luma/chroma viewport start and dimensions, and primary/secondary surface address tracking.
- Request/timing state: TTU request delivery cycles, QoS fixed levels and ramp disable bits, vblank/flip/nominal PTE/meta timing, prefetch ratios, per-line delivery timing, destination timing, and p-state-force controls.
- VM and memory state: VMID selection, system aperture bounds, L1 TLB enable/system-access behavior, DMDATA VM fault/underflow/late/done status, DCC/TMZ surface controls, DPTE/TPTE/PDE memory power force/disable/status, cursor memory power, and HUBPRET memory power.
- Interrupt and status state: surface flip interrupt masks/types/clears/status, HUBPRET vblank/read-line interrupt controls, HUBPREQ status registers for self-refresh, p-state allowance, QoS urgent, vblank, recovery/flush, flip active, and 3D LUT status.
- Cursor and metadata state: cursor surface address, size, position, hotspot, stereo offsets, destination offset, DMDATA address/control/QoS/status/SW data, and 3D LUT address/control/DLG timing.
- MALL and clock state: MALL request/retrieve/prefetch status, sub-viewport MALL fields, MCACHE IDs, clock gate disable/on status bits, and DCFCLK/DPPCLK measurement windows.

## Dependencies

- The matching offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` are required to turn these field masks into complete register access tables.
- AMD display register helper macros and functions consume these names through token pasting and field update logic. Common patterns in this driver family include generated register lists, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related MMIO helpers.
- DCN HUBP/HUBPREQ/HUBPRET/cursor implementation code depends on the field names staying exactly aligned with the generated register tables for each instance.
- The numeric field meanings depend on the ASIC register specification or generator database. This chunk supplies bit positions and masks, not value enumerations.
- Neighbor chunks are required for complete register groups at both edges of this range.

## Risks And Invariants

- Exact generated values are the core invariant. A changed shift or mask can silently program the wrong bits inside a hardware register.
- Name spelling is part of the API. Token-pasting consumers will fail to compile, or worse select a different field, if prefixes such as `HUBPREQ1`, `HUBPREQ2`, `CURSOR0_1`, or suffixes such as `_C`, `_HIGH`, `_STATUS_CLEAR`, and `_INT_STATUS` are changed.
- Repeated instances must remain structurally aligned. `HUBP1`, `HUBP2`, and the start of `HUBP3` use the same register shapes; accidental copy/paste drift between instances would be hard to detect from C type checking alone.
- Mask width must match shift and hardware field width. Many fields are packed tightly, such as 1-bit status flags, 2-bit power states, 4-bit QoS/VMID fields, 14- to 23-bit timing counters, and 32-bit low address fields.
- Status-clear fields are risky because consumers may write one to clear latched hardware state. Confusing status bits with clear bits can lose diagnostic state or leave interrupts asserted.
- Address high/low pairs and `_C` chroma variants are split across separate macros. Consumers need the correct pair for 64-bit addresses and luma/chroma planes.
- Some macros in this requested range are partial groups due to chunk boundaries. Automated validation must not treat the missing earlier/later fields as absent from the full source file.
- These are hardware-facing macros; changing them should generally happen only through the register generator or an audited sync with the authoritative ASIC register database.

## Unresolved Cross-Chunk References

- Lines before 7561 contain the start of `HUBPREQ0_DCN_CUR1_TTU_CNTL0`, including `REFCYC_PER_REQ_DELIVERY__SHIFT`; this chunk only contains the later shifts and all masks for that register.
- Lines before 7561 also contain earlier `HUBPREQ0` surface address, surface control, flip, TTU, and QoS definitions needed to understand the full `HUBPREQ0` block.
- Lines after 10075 contain the remaining masks for `HUBP3_DCHUBP_CNTL`, including timeout threshold/status clear/interrupt enable and underflow status/clear masks.
- Lines after 10075 also contain the rest of `HUBP3`, likely mirroring the complete `HUBP1` and `HUBP2` groups visible in this chunk, plus later `HUBPREQ3`, `HUBPRET3`, cursor, and subsequent display blocks.
- The offset header and consuming DCN 4.1.0 C files are outside this chunk, so absolute MMIO addresses and actual programming sequences cannot be verified here.
- The generated-source database is outside this chunk; field value enumerations and hardware reset/default behavior are not visible from masks and shifts alone.
