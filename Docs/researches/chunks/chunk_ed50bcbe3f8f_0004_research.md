# Chunk Research: chunk_ed50bcbe3f8f_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 7585-10084

## Scope Summary

This chunk is part of a generated AMD DCN 3.2.0 register shift/mask header. It contains `#define` constants for bit-field shifts and masks only; there are no functions, executable statements, types, or local variables. The macros are the hardware register API used by AMD display driver code to pack and unpack MMIO register fields for HUBP, HUBPREQ, HUBPRET, cursor, and display metadata blocks.

The chunk begins in the tail of the `HUBPRET0_HUBPRET_READ_LINE_STATUS` register and then covers these address blocks:

- `dcn_dc_dcbubp0_dispdec_cursor0_dispdec`: full `CURSOR0_0_*` cursor and DMDATA field definitions.
- `dcn_dc_dcbubp1_dispdec_hubp_dispdec`: full `HUBP1_*` surface, viewport, request-size, clock, MALL, and status field definitions.
- `dcn_dc_dcbubp1_dispdec_hubpreq_dispdec`: full `HUBPREQ1_*` request/flip/address/timing/VM/memory/status field definitions.
- `dcn_dc_dcbubp1_dispdec_hubpret_dispdec`: full `HUBPRET1_*` timing/read-line/interrupt field definitions.
- `dcn_dc_dcbubp1_dispdec_cursor0_dispdec`: full `CURSOR0_1_*` cursor and DMDATA field definitions.
- `dcn_dc_dcbubp2_dispdec_hubp_dispdec`: full `HUBP2_*` definitions matching the HUBP1 block shape.
- `dcn_dc_dcbubp2_dispdec_hubpreq_dispdec`: full `HUBPREQ2_*` definitions matching the HUBPREQ1 block shape.
- `dcn_dc_dcbubp2_dispdec_hubpret_dispdec`: full `HUBPRET2_*` definitions matching the HUBPRET1 block shape.
- `dcn_dc_dcbubp2_dispdec_cursor0_dispdec`: full `CURSOR0_2_*` cursor and DMDATA field definitions.
- `dcn_dc_dcbubp3_dispdec_hubp_dispdec`: full `HUBP3_*` definitions matching the HUBP1/HUBP2 block shape.
- `dcn_dc_dcbubp3_dispdec_hubpreq_dispdec`: partial `HUBPREQ3_*` definitions, ending at `HUBPREQ3_PREFETCH_SETTINGS_C`.

The range is mechanically repetitive. The same register schemas are replicated across pipe instances by changing prefixes such as `HUBP1`, `HUBP2`, `HUBP3`, `HUBPREQ1`, `HUBPREQ2`, `HUBPREQ3`, `HUBPRET1`, `HUBPRET2`, and `CURSOR0_0` through `CURSOR0_2`.

## APIs And Data Surface

The exported API surface is a large set of preprocessor constants with names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use the `SHIFT` constant to position a value and the `MASK` constant to isolate a field in a 32-bit register value. These constants are not directly callable APIs, but they are part of the display driver's register programming ABI for this ASIC generation.

Major macro groups in this chunk:

- Cursor register fields for `CURSOR0_0`, `CURSOR0_1`, and `CURSOR0_2`: enable, request mode, magnification, cursor mode, TMZ, pitch, mirroring/rotation bypass, lines per chunk, surface address low/high, size, position, hot spot, stereo offsets, destination X offset, cursor memory power control/status, DMDATA address/control/QoS/status/software data fields.
- HUBP surface layout fields for `HUBP1`, `HUBP2`, and `HUBP3`: surface pixel format, rotation, horizontal mirror, alpha plane enable, address configuration, tiling configuration, primary/secondary viewport start and dimensions for luma and chroma, request size configuration, HUBP control/status, clock control, VMPG, MALL, SubVP, measurement windows, and MALL status.
- HUBPREQ request fields for `HUBPREQ1`, `HUBPREQ2`, and partially `HUBPREQ3`: surface pitch, VMID, primary/secondary surface and metadata addresses for luma/chroma, surface control, flip control, flip interrupts, in-use/earliest-in-use addresses, DCN expansion mode, TTU/QoS controls, VM aperture and L1 TLB controls, blanking offsets, destination dimensions, prefetch settings, vblank/flip/nominal timing parameters, per-line delivery, cursor timing settings, memory power controls, p-state force, and status registers.
- HUBPRET timing fields for `HUBPRET1` and `HUBPRET2`, plus the last six `HUBPRET0_HUBPRET_READ_LINE_STATUS` macros at the beginning of the chunk: DET buffer plane base, pack/crossbar selection, memory power controls/status, read-line control, read-line start/end windows, interrupt mask/type/clear/status bits, read-line value, and read-line status.

Representative field semantics visible in the names:

- Address fields are split into low 32-bit and high 16-bit portions, with VMID stored in high-address registers for in-use tracking.
- Luma/chroma variants use `_C` suffixes, for example `DCSURF_PRIMARY_SURFACE_ADDRESS_C`, `VRATIO_PREFETCH_C`, and chroma viewport fields.
- Primary/secondary surface variants distinguish stereo or multi-surface programming paths.
- Status and clear fields coexist in the same control/status registers, for example underflow and timeout status/clear bits in `HUBP*_DCHUBP_CNTL`, DMDATA fault/underflow clear bits in `HUBPREQ*_DCN_DMDATA_VM_CNTL`, and flip interrupt clear/status bits in `HUBPREQ*_DCSURF_SURFACE_FLIP_INTERRUPT`.

## Control Flow And Programming Model

There is no direct control flow in this header. The implied control flow comes from the register programming sequence used by the display driver:

1. Resource initialization includes `dcn/dcn_3_2_0_sh_mask.h` and builds per-ASIC shift/mask tables, such as `hubp_shift` and `hubp_mask`.
2. Higher-level HUBP code selects a pipe instance and register block through companion register-address macros from the same generated ASIC register set.
3. Driver helpers write fields by combining values with the corresponding `__SHIFT` and `_MASK` macros.
4. Status paths read MMIO registers and extract fields using the same constants.

Within this chunk, the ordering follows hardware block layout rather than C dependency order. For each register comment, the generator emits all field shifts first and then all field masks. Driver-side field writers rely on the invariant that every field has both a shift and a mask with a matching prefix and field name.

The repeated pipe blocks imply a pipe-indexed control pattern. Code can program pipe 1, 2, or 3 using the same logical operations while the macro prefixes and address tables select the hardware instance. The visible `HUBPREQ3` block is incomplete because the requested chunk ends before the generated pipe-3 request block finishes.

## State Represented

The macros describe hardware state, not software-owned state. Important state categories visible in this chunk are:

- Surface format and memory layout: pixel format, rotation, mirror, alpha enable, address pipe/interleave configuration, tiling mode, metadata layout, pitch, and primary/secondary luma/chroma addresses.
- Viewport and scanout geometry: primary and secondary viewport starts/dimensions, cursor position/size/hot spot, destination dimensions, scaler-relative position, and blanking offsets.
- Request generation and timing: swath height, PTE row height, chunk sizes, TTU control, QoS watermarks, prefetch ratios, vblank/flip/nominal timing parameters, per-line delivery cadence, and cursor request adjustment.
- Virtual memory and protection: VMID, system aperture low/high addresses, L1 TLB enable/system access mode/unmapped access, TMZ bits for cursor, DMDATA, primary/secondary surfaces, and metadata surfaces.
- Flip and synchronization state: update lock, flip type, pending flags, stereo sync controls, GSL enable/mask, triple buffering enable, flip interrupts, in-use and earliest-in-use addresses.
- Power management: HUBP clock controls, memory power force/disable/status fields for cursor, HUBPREQ memories, HUBPRET memories, MALL/sub-viewport controls, VMPG configuration, UCLK p-state force, MALL status, and self-refresh/p-state status flags.
- Diagnostics and interrupts: underflow, timeout, segment allocation errors, DMDATA done/fault/underflow/late, read-line interrupts, vblank status, pipe recovery/flush, and MALL/UCLK/FCLK status fields.

Several fields are write-one-clear or status-clear style by naming convention, such as `*_CLEAR`, `*_STATUS_CLEAR`, and interrupt clear fields. The header does not encode access type; consumers must know from hardware documentation or companion driver logic whether a field is read-only, write-only, write-one-clear, or read/write.

## Dependencies

Direct dependencies are preprocessor-only:

- This header is included by DCN32 display components such as `dmub_dcn32.c`, `irq_service_dcn32.c`, GPIO code, clock manager code, and DCN32 resource code.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c` builds `hubp_shift` with `HUBP_MASK_SH_LIST_DCN32(__SHIFT)` and `hubp_mask` with `HUBP_MASK_SH_LIST_DCN32(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.h` defines `HUBP_MASK_SH_LIST_DCN32`, extending the DCN31 HUBP mask list with DCN32-specific MALL/VMPG/p-state fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.h` and older HUBP headers define the common `HUBP_SF(...)` field-list macros that name many `HUBP0`, `HUBPREQ0`, and `CURSOR0_0` fields. Resource register-list macros remap those logical field names to instance-specific register addresses.

The current chunk contains instance-specific definitions for pipes 1, 2, and 3, but many shift/mask list macros are written against logical pipe-0 names. The generated register-address tables and `HUBP_SF` macro machinery bridge that logical naming to per-instance arrays. This is an important cross-file dependency: changing field names here without coordinated changes to the list macros or address macros breaks table initialization at compile time.

## Risks And Invariants

Key risks in this chunk:

- Bit-position correctness is critical. A wrong `__SHIFT` or `_MASK` silently programs the wrong hardware bits and can cause display corruption, hangs, bad power behavior, VM faults, or missed interrupts.
- The generated naming convention is part of the build contract. Field-list macros synthesize names from register and field tokens; any local rename, missing `_MASK`, missing `__SHIFT`, or typo breaks compilation or, worse, selects an unintended field if a similarly named macro exists.
- Pipe-instance replication must stay consistent. `HUBP1`, `HUBP2`, and `HUBP3` blocks largely mirror each other; any divergence should be assumed suspicious unless backed by ASIC documentation.
- Some macro names encode quirks or likely historical typos, for example `SURFACE_INUSE_RAED_NO_LATCH`. Consumers must use the generated spelling exactly.
- The header does not express field width constraints beyond masks. Callers must still validate input values before shifting them into a field; oversized values can be truncated or clobber neighboring fields if helper code does not mask correctly.
- Several registers mix control, status, and clear bits. Read-modify-write helpers must preserve or intentionally write clear bits; accidental writes to `*_CLEAR` fields can drop diagnostics or acknowledge interrupts unexpectedly.
- The chunk ends mid-`HUBPREQ3` block. A report or tool that treats line 10084 as a complete pipe-3 request definition would miss the remaining vblank, flip, nominal timing, delivery, memory power, p-state, and status fields.

Useful invariants visible here:

- Most fields are represented by exactly two macros: a `__SHIFT` value and a `_MASK` value.
- Register comments precede the macros for that register.
- Surface address low fields are full 32-bit masks, while high address fields commonly use 16-bit masks.
- Viewport, cursor, timing, and QoS fields commonly pack two values into low/high portions of a 32-bit register.
- HUBPREQ1 and HUBPREQ2 are complete and structurally identical in this line range; HUBPREQ3 follows the same pattern until the chunk boundary.

## Unresolved Cross-Chunk References

- The first six lines in this chunk are the end of `HUBPRET0_HUBPRET_READ_LINE_STATUS`; the start of `HUBPRET0` control/read-line/interrupt definitions is in the previous chunk.
- `CURSOR0_0` is complete here, but its companion `HUBP0`, `HUBPREQ0`, and most `HUBPRET0` definitions are outside this chunk. Cross-chunk readers need those earlier definitions to understand pipe 0 as a whole.
- `HUBPREQ3` is incomplete here. The next chunk continues with `HUBPREQ3_VBLANK_PARAMETERS_0` and later pipe-3 request fields.
- The actual register address macros are not in this chunk. This file supplies shifts and masks only; companion generated headers and resource macros map these fields to MMIO addresses.
- The semantic meaning of enumerated values such as pixel formats, tiling modes, expansion modes, p-state force values, and memory power states is not defined here. Those meanings must be resolved from AMD hardware documentation or higher-level driver code that writes the fields.
- Driver helper functions that use these masks, such as HUBP cursor, flip, VM, prefetch, MALL, and power-management code, are outside this chunk. This report therefore identifies the available bit-field surface but not every runtime call path that reaches it.
