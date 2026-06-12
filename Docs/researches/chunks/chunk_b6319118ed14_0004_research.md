# Chunk Research: chunk_b6319118ed14_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 7106-9464

## Scope

This chunk is a generated C preprocessor bitfield slice for AMD MMHUB 9.4.1 registers. It contains mask and shift constants only; there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts in the tail of `DAGB4_RD_GMI_CNTL`, immediately after that register's shift definitions from the previous chunk, continues through the rest of the `DAGB4` data-arbitration/global-buffer register fields, and then begins the `mmhub_ea_mmeadec0` address block. It ends at `MMEA0_ADDRNORM_LIMIT_ADDR5`; the matching `MMEA0_ADDRNORM_OFFSET_ADDR5` and later address-normalization controls are outside this requested range.

## APIs And Data Defined

- The public API surface is 2,182 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros define bit positions and bit masks for use with the matching MMHUB 9.4.1 offset/default headers and AMDGPU register access helpers.
- `DAGB4` visible state includes read-side address DAGB controls, output max-burst and lazy timers per VC0-VC7, clock-gating test/trim controls for RD/WR/L1TLB/ATCVM paths, client and VC arbitration controls, credit pools, pending/busy status bitmaps, FIFO/credit-full status, GPU snoop override bitmaps, DAGB delay injection, VC remapping, performance counters, and reserved 32-bit registers.
- `DAGB4_WRCLI0` through `DAGB4_WRCLI15` share a repeated field layout: virtual channel, TLB-credit check, high/low urgency thresholds, max/min bandwidth enables and values, OSD limiter enable, and max OSD.
- `DAGB4_RD_VC0` through `DAGB4_RD_VC7` and `DAGB4_WR_VC0` through `DAGB4_WR_VC7` share a repeated VC control layout: STOR/EA credits, max/min bandwidth gating, and OSD limit fields.
- `DAGB4` performance-counter definitions expose low/high counter fields, compare value bits, three per-counter config registers, and result control fields for select/start/stop/enable/clear/saturate behavior.
- `MMEA0_DRAM_*` and `MMEA0_GMI_*` definitions map client IDs to groups, groups to virtual channels, lazy accumulation delays/timeouts, CAM depths and reorder limits, page burst thresholds, and priority-aging/queuing/fixed/urgency/quantum fields.
- `MMEA0_GMI_RD_PRI_URGENCY_MASKING` and `MMEA0_GMI_WR_PRI_URGENCY_MASKING` define one-bit masks for CID0-CID31, giving per-client urgency masking on GMI read and write priority paths.
- `MMEA0_ADDRNORM_BASE_ADDR0` through `BASE_ADDR5`, `LIMIT_ADDR0` through `LIMIT_ADDR5`, and visible offset registers for ranges 1 and 3 define address range validity, legacy MMIO-hole enable, interleave channel/die/socket/address selection, base and limit address fields, destination fabric ID fields, and high-address offset fields.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly when included C code expands register-field helpers to read, write, or update MMIO registers.

The usual consuming flow is:

1. A MMHUB 9.4.1 implementation includes `mmhub_9_4_1_offset.h`, `mmhub_9_4_1_sh_mask.h`, and often `mmhub_9_4_1_default.h`.
2. Code selects an offset macro such as `mmDAGB4_WRCLI0` or `mmMMEA0_ADDRNORM_BASE_ADDR0` from the offset header.
3. It combines field values with the shift/mask macros from this chunk, usually through register-update helpers or local bitfield packing.
4. MMIO writes program arbitration, credit, address-normalization, decode, or performance-counter state; MMIO reads decode status or counter fields using the same masks and shifts.

Bad field metadata changes runtime behavior without adding visible C control-flow changes: a wrong mask or shift can program the wrong bits while the source still compiles.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- It defines compile-time constants used to access mutable hardware state in the MMHUB data-arbitration global buffer (`DAGB4`) and MMEA0 memory decode/address-normalization blocks.
- `DAGB4` fields affect request arbitration, bandwidth windows, VC assignment/remapping, STOR/EA/TLB/data/misc credits, OSD limits, lazy timers, clock gating, pending/busy reporting, FIFO fullness, and performance-counter collection.
- `MMEA0_DRAM_*` and `MMEA0_GMI_*` fields affect how DRAM and GMI clients are grouped, routed to VCs, delayed/coalesced, prioritized, masked for urgency, and constrained by burst/CAM/reorder thresholds.
- `MMEA0_ADDRNORM_*` fields affect physical address range decoding and normalization: valid ranges, base/limit values, destination fabric IDs, high-address offsets, interleaving topology, and legacy MMIO-hole behavior.
- The full-width `*_PENDING`, `*_SNOOP_OVERRIDE`, reserve, counter-low, FIFO-full/empty, and urgency-mask registers expose bitmap-style state where each bit or all 32 bits are meaningful, depending on the register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` includes `mmhub/mmhub_9_4_1_sh_mask.h`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`; it supplies register addresses such as `mmDAGB4_WRCLI0`, `mmMMEA0_GMI_RD_PRI_URGENCY_MASKING`, and `mmMMEA0_ADDRNORM_BASE_ADDR0`.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_default.h`; visible related defaults include `mmDAGB4_WRCLI0_DEFAULT`, `mmMMEA0_GMI_RD_PRI_URGENCY_MASKING_DEFAULT`, and `mmMMEA0_ADDRNORM_BASE_ADDR0_DEFAULT`.
- AMDGPU MMIO helpers and register-update macros outside this header provide the actual access path. This chunk only supplies field constants.
- Closely related generated headers, such as `mmhub_1_8_0_sh_mask.h`, contain very similar `DAGB4` and `MMEA0` field layouts, but MMHUB 9.4.1 must be treated as the authoritative contract for this ASIC.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed shift or mask can silently target the wrong field while preserving macro names and successful compilation.
- Shift/mask pairs must remain consistent. For every visible complete field, the mask width and low bit must match the corresponding `__SHIFT` value.
- The requested range starts mid-register: lines 7106-7109 contain only `DAGB4_RD_GMI_CNTL` masks, while its shift definitions are in the previous chunk. A chunk-local validator must not flag those masks as orphaned without checking the previous range.
- The requested range ends immediately before `MMEA0_ADDRNORM_OFFSET_ADDR5`; address range 5 is therefore incomplete in this chunk compared with ranges 1 and 3, which include visible offset registers.
- Repeated layouts are intentional but fragile. `DAGB4_WRCLI0-15`, `DAGB4_RD/WR_VC0-7`, DRAM/GMI read/write groups, priority quantum registers, and CID0-CID31 masks depend on regular generated numbering.
- Address-normalization fields differ across MMHUB generations. In this chunk, base registers include channel, die, and socket interleave fields; older nearby headers may not, so cross-generation copying is risky.
- Full-width masks such as `0xFFFFFFFFL` are intentional for bitmap or reserve/counter fields and should not be reduced by generic "unused upper bits" cleanup.
- Manual edits are high risk because consumers use token-pasted macro names and generated register metadata. Regeneration from the hardware register source is safer than hand changes unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- `DAGB4_RD_GMI_CNTL__EA_CREDIT__SHIFT`, `LEVEL__SHIFT`, `MAX_BURST__SHIFT`, and `LAZY_TIMER__SHIFT` are immediately before line 7106 in the previous chunk.
- The rest of `MMEA0_ADDRNORM_*` after line 9464 is outside this chunk, including `MMEA0_ADDRNORM_OFFSET_ADDR5`, DRAM/GMI hole controls, non-power-of-two channel config, and later address-normalization fields.
- Register offsets and base indexes are outside this file in `mmhub_9_4_1_offset.h`; this chunk alone cannot form MMIO addresses.
- Reset/default values are outside this file in `mmhub_9_4_1_default.h`; this chunk does not say which fields are enabled by default.
- Runtime behavior and sequencing are in MMHUB implementation code such as `mmhub_v9_4.c` and related AMDGPU helpers; this generated header provides field definitions only.
