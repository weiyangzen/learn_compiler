# Chunk Research: chunk_ae71cc27cd84_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 4825-7196

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains preprocessor constants only: no functions, types, local storage, branches, loops, or executable statements. The constants expose bitfield positions (`__SHIFT`) and bit masks (`_MASK`) for graphics core, render backend, color buffer, graphics client error/arbiter, RMI, debug, ATC L2, and VM L2/context registers.

The range starts cleanly at the `CC_RB_DAISY_CHAIN` register and ends inside the `VM_CONTEXT9_CNTL` register. Within the requested lines there are 2,187 `#define` entries: 1,096 shift macros and 1,091 mask macros. The five-entry imbalance is caused by the range ending before the final `VM_CONTEXT9_CNTL` masks.

## APIs and Register Interfaces

The public interface in this chunk is the macro namespace itself. Downstream AMDGPU register helpers can use names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` to compose, extract, or preserve hardware register fields in read-modify-write paths.

Major register groups visible here:

- Render backend and graphics tiling fields: `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG_READ`, `GB_TILE_MODE0` through `GB_TILE_MODE31`, and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`. These describe RB routing, graphics address geometry, pipe/interleave/bank layout, tile array modes, pipe config, tile split, micro-tile mode, sample split, bank dimensions, macro-tile aspect, and bank counts.
- Color buffer hardware controls: `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_DCC_CONFIG`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE`. These fields tune cache eviction, blend/resolve/fast-clear optimizations, FIFO depths, read/write arbiter weights, DCC behavior, and user-visible RB harvesting/disable state.
- GCEA block fields under `gc_ea_gceadec2`: EDC counters/control, DSM error injection controls, TCC crossbar credits and max burst controls, probe controls/maps, error status, miscellaneous arbitration settings, SDP backdoor credit counters, and SDP enable.
- RMI block fields under `gc_rmi_rmidec`: general controls/status, subblock status, crossbar config, probe pop logic, XNACK/misc control, demux controls, UTCL1 controls/status, TCIW formatter controls, scoreboard controls/status, arbiter config, clock control, and spare registers.
- DBGU port fields under `gc_dbgu_gfx_dbgudec`: address and data low/high macros for ports A through D.
- ATC L2 fields under `gc_utcl2_atcl2dec`: ATC L2 control, cache index/data registers, cache entry attributes, virtual/physical page data, invalidation delay/ATS credits, busy/parity status, clock-gating, and memory light-sleep controls.
- VM L2 page-fault/cache fields under `gc_utcl2_vml2pfdec`: VM L2 cache controls, invalidation controls, cache bank/size/update controls, parity status, dummy-page fault controls and addresses, protection-fault controls/status/address/default-address registers, identity aperture/physical offset registers, RT class grouping, reserved client-ID bank selection, parity controls, and VM L2 clock control.
- VM context controls under `gc_utcl2_vml2vcdec`: complete `VM_CONTEXT0_CNTL` through `VM_CONTEXT8_CNTL` definitions and the beginning of `VM_CONTEXT9_CNTL`. Each context control register exposes enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.

## Control Flow

There is no runtime control flow in this chunk. The declarative ordering follows the generated-header convention:

1. A comment names the register or address block.
2. Shift constants for that register's fields are listed.
3. Mask constants for the same fields follow.
4. Repeated register families are emitted sequentially by instance number or context number.

C preprocessing makes all definitions globally available after inclusion, so the order mainly matters for human review, generator-diff inspection, and any out-of-tree parsers that assume shifts precede masks.

## State and Data Effects

The chunk defines compile-time constants and has no mutable software state. Hardware state represented by the constants includes:

- Graphics memory layout state, including pipe count, interleave size, bank geometry, shader-engine tiling, RB-per-SE count, row size, tile modes, and macro-tile modes.
- Render backend and color buffer state, including RB daisy-chain mapping, backend disable/redundancy, color/depth compression behavior, blend/fast-clear/resolve optimizations, cache eviction points, FIFO sizing, and memory arbiter weighting.
- GCEA/RMI fabric state, including request/response credits, probe routing, crossbar muxing, arbitration, demux stall policy, XNACK timers, early write ACKs, scoreboard tracking, clock gating, and FIFO/status counters.
- Address translation and VM state, including ATC L2 cache entries, VM L2 cache enable/invalidation/bank selection, dummy-page and protection-fault capture, VM context enablement, page table geometry, and per-fault interrupt/default behavior.

Several macros intentionally cover full 32-bit fields with `0xFFFFFFFFL` masks, especially data/address/counter registers. Packed fields rely on using the matching shift and mask together; writing a field with the wrong mask can alter adjacent hardware control bits.

## Dependencies

- The companion offset register names for this GC 9.1 block live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`. This chunk provides bit positions and masks, not MMIO offsets.
- AMDGPU helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention used here.
- Runtime consumers are AMDGPU graphics, GMC/MMHUB/VM, and initialization paths that include generated ASIC register headers and then program registers through `RREG32`, `WREG32`, `RREG32_SOC15`, `WREG32_SOC15`, or related wrappers. Nearby source patterns show these helpers extracting fields from `GB_ADDR_CONFIG_READ`, programming `VM_L2_CNTL*`, and configuring `VM_CONTEXT*_CNTL` registers.
- The field names encode hardware semantics but not legal values, sequencing rules, reset defaults, clear-on-write behavior, or access type. Those are defined by hardware programming guides and higher-level driver code outside this generated header.
- Similar field names exist in other GC, MMHUB, and older ASIC-family headers. Cross-generation similarity is useful for orientation but does not make those files interchangeable with this GC 9.1 contract.

## Risks and Invariants

- This is generated hardware interface data. Manual edits are high risk because a single wrong shift or mask can compile cleanly while programming an adjacent hardware bit.
- Repeated families must stay structurally consistent: `GB_TILE_MODE0` through `GB_TILE_MODE31` share the same five-field layout; `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` share the same four-field layout; `VM_CONTEXTn_CNTL` registers share the same fault/control layout.
- The line range ends mid-register. A chunk-local parser would see `VM_CONTEXT9_CNTL` shifts plus only the first fourteen masks; the masks for read-default, write interrupt/default, and execute interrupt/default continue after this chunk.
- Some register names include `MASK` as part of the field name, such as RMI skid FIFO error mask fields. Their generated mask macros therefore contain `MASK_MASK`; this is intentional and should not be normalized away.
- Status, error-clear, and fault-control bits appear close together in GCEA, RMI, ATC L2, and VM L2 registers. Downstream read-modify-write code must know which fields are status-only, sticky, write-one-to-clear, or control bits from sources outside this chunk.
- Full-width masks use the `L` suffix and rely on the Linux kernel build environment's integer width and helper macro behavior. Ad hoc tooling should treat them as 32-bit hardware masks rather than signed arithmetic values.

## Unresolved Cross-Chunk References

- The immediately preceding chunk contains `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, and earlier `CC_RB_BACKEND_DISABLE` definitions that provide context for the render-backend and address-configuration fields at this chunk's start.
- The `VM_CONTEXT9_CNTL` register continues after line 7196 with the remaining masks, and later chunks likely continue with `VM_CONTEXT10_CNTL` and higher VM context controls.
- Register offsets and base-instance information are unresolved in this chunk and must be read from `gc_9_1_offset.h` and SOC15/IP offset infrastructure.
- Valid programming values for tile modes, macro-tile modes, DCC settings, RMI arbitration, GCEA error injection, ATC L2 probing, VM L2 controls, and VM context fault policy are not defined here.
- Runtime sequencing, locking, reset ordering, and fault-handling policy are implemented in AMDGPU code outside this generated shift/mask header.
