# Chunk Research: chunk_bec62aa53fbf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 7588-9919

## Scope

This chunk is a generated AMD GC 11.0.0 shift/mask header segment. It contains preprocessor constants only: register bitfield `__SHIFT` values and matching `_MASK` values for graphics core hardware registers. There are no C functions, types, includes, branches, loops, or direct MMIO reads/writes in this range.

The visible slice contains 2,195 `#define` lines: 1,102 shift definitions and 1,093 mask definitions. The mismatch is expected from chunk boundaries: the chunk starts with the tail mask for `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` and ends inside `GCEA_DSM_CNTL2A` after several shift definitions whose masks continue in the following chunk.

Visible address-block groupings are:

- Tail of texture-addressing control/status fields before the next address-block marker.
- `gc_gdsdec`: GDS status, protection fault, EDC, and DSM/error-injection fields.
- `gc_rbdec`: depth buffer, render backend, graphics backend, color buffer, DCC, cache, FIFO, watermark, arbitration, and clock-gating fields.
- `gc_gceadec`: GCEA DRAM/IO client-to-group mapping, virtual-channel mapping, lazy request accumulation, CAM depth/reorder controls, priority, urgency, masking, quantization, SDP credits/reserves, and throttling.
- `gc_gceadec2`: GCEA misc arbitration, latency sampling, MAM controls, EDC counters, and DSM/error-injection controls.

## APIs and Definitions

The exported API surface is the macro namespace consumed by AMDGPU code and generated register-access helpers:

- `REGISTER__FIELD__SHIFT` defines the least-significant bit position of a field.
- `REGISTER__FIELD_MASK` defines the bit mask for the field in the register value.
- Register comments such as `//DB_DEBUG4` and address-block comments such as `// addressBlock: gc_rbdec` are generated grouping metadata, not C-visible symbols.

Major visible macro families:

- `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH` expose texture-addressing point-sampling, coordinate truncation, FIFO empty/busy status, and scratch fields. `TA_CNTL_AUX` is only represented by the final `ARRAY_ROUND_MODE_MASK` from a prior register block.
- `GDS_*` fields cover global data share configuration/status, protection-fault attribution, VM protection faults, EDC counters, order-allocator DED/SED indicators, and DSM single-write/error-injection controls for GDS memories, queues, PHY RAMs, and pipe memories.
- `DB_*` fields cover depth-buffer debug controls, fast depth/stencil behavior, compression and decompression toggles, tile/cache/FIFO depths, stutter thresholds and timeouts, credit limits, watermarks, subtile sample positions, last-of-burst behavior, clock-control overrides, and exception/panic handling.
- `CC_RB_*`, `GB_*`, and `CB_*` fields cover render backend redundancy/disable/daisy-chain state, graphics backend address configuration and backend mapping, color-buffer hardware controls, DCC configuration, cache eviction points, SRAM clock gating, and color-buffer memory-arbiter read/write policy.
- `GCEA_DRAM_*` and `GCEA_IO_*` fields define client ID to group maps, group to virtual-channel maps, request accumulation/lazy behavior, CAM depth/reorder limits, priority aging/fixed/queuing/urgency coefficients, urgency masking per client ID, and quantization thresholds.
- `GCEA_SDP_*` fields define final SDP arbitration limits, read-only virtual-channel flags, error/halt behavior, DRAM/GMI throttles, IO priorities, tag/response/request credits, and VC credit reserves.
- `GCEA_MISC`, `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, `GCEA_EDC_CNT*`, and `GCEA_DSM_CNTL*` fields define relative arbitration priority, early write-return policy, link-manager thresholds, latency sampler filters, MAM/ARAM/DBIT flush-tracker behavior, EDC SEC/DED/SED counters, and DSM/error-injection settings for DRAM/GMI/IO command/data/page memories.

Empty or marker-only comments are also visible: `CB_DCC_CONFIG2`, `GCEA_DSM_CNTLB`, and the start/end address-block comments contain no field macros in this chunk.

## Control Flow

There is no executable control flow. Driver code elsewhere selects these macros at compile time when constructing register values, extracting hardware status, or applying golden-register programming.

The only ordering visible here is generated register layout order. Within most register comments, all `__SHIFT` macros appear first and the corresponding `_MASK` macros follow. Consumers should not infer runtime sequencing from that order; synchronization, read/modify/write policy, and reset ordering are implemented outside this header.

## State

This chunk models hardware register state as static bitfield metadata:

- Each `__SHIFT` value is a bit offset, usually expressed as a hexadecimal literal from `0x0` through `0x1f`.
- Each `_MASK` value is a 32-bit field mask with an `L` suffix, including full-register masks such as scratch/spare/unused masks and packed multi-field masks.
- Many registers pack repeated small fields across all 32 bits. Examples include client-ID group maps using two bits per CID, urgency masks using one bit per CID, threshold registers using byte-wide group fields, and EDC counters using two-bit count fields.
- Several field names intentionally expose reserved or spare regions (`UNUSED`, `SPARE`, `RESERVED_FIELD`). These still reserve bit positions in the ABI between generated headers and hardware documentation.
- Mutable state is not stored in software here. The represented state lives in GC hardware registers read or written through offset macros from sibling generated headers.

## Dependencies

This header depends on the generated AMD register-header contract:

- Offset symbols for these same registers live in sibling GC 11.0.0 offset headers; this file supplies field positions and masks only.
- AMDGPU register helper macros elsewhere must combine the correct ASIC-specific offset macro with the matching shift/mask macro. A mask from this file used with a different ASIC generation can compile but target incompatible bit positions.
- Higher-level driver tables, including golden settings and fault/status reporting code, depend on stable macro names such as `GDS_PROTECTION_FAULT`, `CB_HW_CONTROL_*`, `DB_DEBUG*`, and `GCEA_*`.
- Field meanings such as EDC SEC/DED/SED, DSM error injection, MAM flushing, RMI credits, cache eviction points, and virtual-channel priorities depend on hardware documentation and adjacent generated register-address files; this chunk does not define valid values, reset defaults, access permissions, or side effects.

## Risks

- Manual edits are high risk because these constants mirror generated hardware register definitions. A wrong shift or mask can silently corrupt unrelated register bits while still compiling cleanly.
- The chunk begins mid-register: `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` appears without its matching shift and without the rest of `TA_CNTL_AUX` in this range.
- The chunk ends mid-register: `GCEA_DSM_CNTL2A` includes only the first ten shift definitions in this range; its remaining shifts and masks continue after line 9919.
- Several marker comments have no field definitions in this slice (`CB_DCC_CONFIG2`, `GCEA_DSM_CNTLB`). A merge pass should preserve them as generator/block-boundary signals, not treat them as missing code.
- Repeated register families are easy to misread. DRAM vs IO, RD vs WR, `MAP0` vs `MAP1`, `CNTL` vs `CNTLA`, and `CNTL2` vs `CNTL2A` names encode different hardware paths despite near-identical field layouts.
- Some generated field names include double `MASK` wording, for example urgency-mask fields whose macro names end in `_MASK_MASK`. This is part of the generated naming contract and should not be mechanically simplified.
- Test/error-injection controls (`DSM`, `EDC`, protection-fault, and halt/error bits) may have hardware side effects when written by consumers. This header does not encode which fields are read-only, write-one-to-clear, privileged, or unsafe outside diagnostics.

## Unresolved Cross-Chunk References

- Prior chunk: full `TA_CNTL_AUX` definition, including `ARRAY_ROUND_MODE__SHIFT` and the earlier masks for texture addressing controls before line 7588.
- Prior chunk or generated block metadata: any address-block context immediately before `TA_CNTL2`; this chunk starts before the `gc_gdsdec` marker.
- Following chunk: completion of `GCEA_DSM_CNTL2A`, including the missing fields after `IOWR_DATAMEM_SELECT_INJECT_DELAY__SHIFT` and the matching masks.
- Following chunk: `GCEA_GL2C_XBR_CREDITS` begins immediately after `GCEA_DSM_CNTL2A` and belongs to the same broader generated GCEA region.
- External generated headers: the corresponding GC 11.0.0 offset/header files are required to map these field definitions to actual MMIO register addresses.
