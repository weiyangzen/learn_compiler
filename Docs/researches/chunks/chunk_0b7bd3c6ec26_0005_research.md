# Chunk Research: chunk_0b7bd3c6ec26_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 10063-12437

## Scope

This chunk is a middle slice of the generated AMD GC 10.1.0 shift/mask register header. It contains C preprocessor constants for register bitfield shifts and masks; it has no functions, structs, enums, executable statements, or include-guard boundary.

The requested range starts inside the `GB_TILE_MODE24` definition, with only its final masks visible, then continues through complete `GB_TILE_MODE25`-`GB_TILE_MODE31`, `GB_MACROTILE_MODE0`-`GB_MACROTILE_MODE15`, color-buffer and RMI/GCVM-related fields, and ends inside `GCVM_CONTEXT2_CNTL` after five shift definitions. The visible range has 2,183 `#define` lines: 1,093 `__SHIFT` constants and 1,090 `_MASK` constants. The mismatch is expected from the partial register definitions at both chunk boundaries.

Visible address-block comments identify generated register groups for `gc_gceadec2`, `gc_spipdec2`, `gc_gceadec3`, `gc_rmi_rmidec`, `gc_pmmdec`, `gc_utcl1dec`, `gc_gcatcl2dec`, `gc_gcvml2pfdec`, and `gc_gcvml2vcdec`. The earlier part of the chunk continues register definitions without a new address-block marker.

## APIs And Data Defined

The API surface is macro-only. Each register field is represented by a pair of constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants to construct, extract, and update MMIO register bitfields in GC 10.1.0 hardware registers.

Major visible register families:

- `GB_TILE_MODE24` fragment, complete `GB_TILE_MODE25`-`GB_TILE_MODE31`, and `GB_MACROTILE_MODE0`-`GB_MACROTILE_MODE15`: graphics backend tile-array mode, pipe configuration, tile split, micro-tile mode, sample split, bank width/height, macro-tile aspect, and bank-count fields.
- `CB_*` and `GC_USER_RB_*`: color buffer hardware controls, DCC configuration, memory read/write arbiter weights, GL2 cache policy, stutter read-latency thresholds, cache eviction points, render-backend redundancy, and backend-disable fields.
- `gc_gceadec2` and `gc_gceadec3` `GCEA_*`: address-decoder/SDP controls, virtual-channel credits, request pass/write/atomic overrides, memory arbitration, latency sampling, performance counters, EDC counters, DSM controls, GL2C/XBR credits and maxburst, probe mapping, error status, DRAM bank arbitration, address hashing, return-memory reservation, and SDP enablement.
- `gc_spipdec2` `SPI_*`: PQ event scanning/queue controls, compute pipe selection, and WIF threshold fields.
- `gc_rmi_rmidec` `RMI_*`, `CC_RMI_REDUNDANCY`, and `GC_USER_RMI_REDUNDANCY`: RMI global control/status, xbar configuration, UTCL1/XNACK controls, demux, formatter, scoreboard, arbiter, clock, CID map, spare bits, and redundancy repair fields.
- `gc_pmmdec` and `GCR_*`: PMM mode/disable status plus GCR PIO access, global control, target disable, command/status, and spare fields.
- `gc_utcl1dec`: `UTCL1_CTRL`, `UTCL1_ALOG`, invalidation-request disable, and GCRD target-disable masks for L1 translation/cache behavior.
- `gc_gcatcl2dec`: `GC_ATC_L2_*` controls, cache-data windows, parity/status fields, clock gating, memory power, and SDP port controls.
- `gc_gcvml2pfdec`: `GCVM_L2_*` controls/status, dummy-page and invalidation controls, protection-fault controls/status/addresses/defaults, identity aperture/physical offset fields, MM group route classes, reserved client IDs, parity controls, clock controls, GCR control, and walker throttle fields.
- `gc_gcvml2vcdec`: complete `GCVM_CONTEXT0_CNTL` and `GCVM_CONTEXT1_CNTL` field definitions, plus the first five `GCVM_CONTEXT2_CNTL` shifts.

## Control Flow

There is no runtime control flow in this chunk. The generated constants participate in control flow indirectly when included by C files that program registers:

1. A GC/GFX/KFD source includes `gc/gc_10_1_0_offset.h` and this `gc/gc_10_1_0_sh_mask.h`.
2. Register-access macros select an MMIO register offset from the offset header.
3. Bitfield helper macros use this chunk's `__SHIFT` and `_MASK` constants to compose or decode field values.
4. The resulting values are read from or written to hardware through amdgpu/KFD register access helpers.

Bad constants in this chunk can change runtime behavior by programming wrong field positions while still compiling cleanly.

## State And Data Effects

The chunk itself is immutable compile-time data and performs no reads or writes. Consumer code uses it to affect hardware state in graphics tiling, color-buffer behavior, cache and memory arbitration, SDP/GCEA credits, RMI routing/status, PMM/GCR controls, UTCL1 translation behavior, ATC L2 cache behavior, GCVM L2 page-walk/cache/protection-fault handling, and per-VM-context fault policy.

The constants also define how drivers interpret hardware status state. Examples include RMI busy/error fields, ATC L2 parity/status fields, GCEA error/status and EDC count fields, GCVM protection fault status fields, and cache/parity counters.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`; this chunk provides field positions, not register addresses.
- Related generated defaults live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_default.h`.
- Direct include users visible in this tree include `amdgpu/gfx_v10_0.c`, `amdgpu/gfxhub_v2_0.c`, `amdgpu/nv.c`, `amdgpu/mxgpu_nv.c`, `amdgpu/sdma_v5_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v10.c`, `amdkfd/kfd_mqd_manager_v10.c`, `amdkfd/kfd_device_queue_manager_v10.c`, and `amdkfd/kfd_packet_manager_v9.c`.
- The same macro naming convention is shared with neighboring generated GC headers such as `gc_10_3_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and later GC versions; cross-version similarity should not be treated as proof that values are interchangeable.
- Register manipulation depends on driver helper macros/functions outside this chunk, typically token-pasting the register and field names into `_MASK`/`__SHIFT` constants.

## Risks And Invariants

- Numeric values are hardware ABI data. Changing a mask or shift can silently corrupt register programming even when all C code still builds.
- Each field's shift and mask must describe the same bit range. Chunk-local pair validation must account for the fact that line 10063 starts mid-register and line 12437 ends mid-register.
- Macro names are part of the API. Token-pasting consumers depend on exact register, field, and suffix spelling, including repeated instance names such as `GCVM_CONTEXT0_CNTL`, `GCVM_CONTEXT1_CNTL`, and `GCVM_CONTEXT2_CNTL`.
- Repeated register shapes are intentional. Examples include tile/macro-tile mode arrays, GCEA performance counter configs, GCEA credit windows, RMI spare/status blocks, reserved client-ID controls, and GCVM context controls.
- The `_MASK_MASK` naming pattern in fields whose logical field name already ends in `MASK` is intentional generated output, for example RMI skid FIFO error-mask fields. It should not be normalized manually.
- Some fields represent fault, parity, invalidation, VMID, and cache-policy controls. Incorrect values can cause GPU hangs, unhandled faults, stale translations, wrong cache behavior, or misleading diagnostic status.
- Reserved and spare fields are still exposed as generated masks; their semantics are not recoverable from this header alone and should not be repurposed without hardware documentation or generator input.

## Unresolved Cross-Chunk References

- Lines before 10063 contain the beginning of `GB_TILE_MODE24`; only its final two masks are visible here.
- Lines after 12437 contain the remaining `GCVM_CONTEXT2_CNTL` shifts and masks, likely followed by later GCVM context definitions in the same repeated pattern.
- The actual register offsets, base indices, and reset defaults are in sibling generated headers, not in this chunk.
- Field enum meanings are not present here. Values for fields such as cache policy, page-table depth, tile mode, arbiter mode, request type, and fault action require external hardware documentation or consuming driver code.
- The generated source database for GC 10.1.0 is not visible, so gaps, reserved ranges, and ASIC-specific field differences cannot be independently justified from this chunk alone.
