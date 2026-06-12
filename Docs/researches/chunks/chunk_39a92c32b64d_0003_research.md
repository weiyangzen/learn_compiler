# Chunk Research: chunk_39a92c32b64d_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 4746-7097

## Scope

This chunk is a middle slice of the generated-style AMD MMHUB 9.3.0 shift/mask header. It contains only C preprocessor `#define` constants and `//REGISTER` group comments. There are no functions, structs, enums, inline helpers, includes, conditionals, storage definitions, or executable statements in this range.

The visible API surface is 2,178 macro definitions. Each register field is represented by the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk starts inside `MMEA0_IO_WR_PRI_URGENCY_MASK` with the masks for `CID6_MASK` through `CID31_MASK`; the matching comment, shifts, and masks for `CID0_MASK` through `CID5_MASK` are before this range. The chunk ends inside `MMEA1_DSM_CNTL` after the shift definitions through `WRET_TAGMEM_ENABLE_SINGLE_WRITE`; the remaining `MMEA1_DSM_CNTL` GMI shifts and all masks are after this range.

## Register Families

- Lines 4746-4771: tail of `MMEA0_IO_WR_PRI_URGENCY_MASK`, defining client-ID urgency mask bits `CID6_MASK` through `CID31_MASK`.
- Lines 4772-5326: completion of the `MMEA0` block visible in this chunk. This covers IO read/write priority quantum registers, SDP arbitration/final priority/credits/reserve controls, request control, misc arbitration/link-manager fields, latency sampling, performance counters, EDC counters, DSM controls, CGTT clock control, EDC mode, error status, and miscellaneous response-order fields.
- Lines 5327-5703: `MMEA1` DRAM client grouping, VC mapping, lazy-response controls, CAM controls, page burst, priority aging/queuing/fixed/urgency, and read/write priority quantum registers.
- Lines 5704-6324: `MMEA1` address normalization and DRAM address decode fields. This includes base/limit/offset/hole/trichannel configuration, bank and misc address-decoder settings, address hash fields, harvest enablement, and repeated address decode instances `ADDRDEC0` and `ADDRDEC1` for base, mask, config, select, column-select, and row-map select fields.
- Lines 6325-6771: `MMEA1` IO client grouping, combine flush, group burst, priority aging/queuing/fixed/urgency, urgency masks, and IO read/write priority quantum registers.
- Lines 6772-7097: `MMEA1` SDP arbitration/final priority/credits/reserve controls, request control, misc fields, latency sampling, performance counters, EDC counters, EDC counter 2, and the beginning of `MMEA1_DSM_CNTL`.

## APIs And Exports

The exported API is the macro namespace for MMHUB MMEA register field encoding. These macros are intended for low-level AMDGPU code that constructs, masks, shifts, or decodes MMIO register values. This header does not provide register offsets; it only defines field layouts.

Important groups in this chunk:

- `MMEA0_IO_RD_PRI_QUANT_PRI[1-3]` and `MMEA0_IO_WR_PRI_QUANT_PRI[1-3]`: four 8-bit `GROUP[0-3]_THRESHOLD` fields per register.
- `MMEA0_SDP_*` and `MMEA1_SDP_*`: SDP arbiter burst limits, final arbiter read-only VC selection, error/halt request behavior, DRAM/IO group priorities, tag/response credit limits, tag reserves, VCC/VCD reserves, and request pass-through/domain-mode controls.
- `MMEA0_MISC` and `MMEA1_MISC`: relative priority mode bits for DRAM/GMI/IO read/write arbiters, RRET swap mode, early SDP original data, link-manager dynamic/halt/reconnect/idle thresholds, midchain/last chip-select favoring, and write-to-read chip-select switching.
- `MMEA0_LATENCY_SAMPLING` and `MMEA1_LATENCY_SAMPLING`: sampler selectors for DRAM/GMI/IO, read/write/atomic traffic type, and per-sampler VC fields.
- `MMEA[0-1]_PERFCOUNTER_*`: low/high counter fields, compare value, per-counter event select ranges, mode, enable, clear, and result-control triggers.
- `MMEA[0-1]_EDC_CNT` and `MMEA[0-1]_EDC_CNT2`: compact 2-bit error counters for DRAM/GMI read command memory, write command/data memory, RRET/WRET tag memory, page memory, and IO command/data memory.
- `MMEA0_DSM_CNTL*`: DSM irritator data and single-write enable controls split across base, A, B, CNTL2, CNTL2A, and CNTL2B registers.
- `MMEA0_CGTT_CLK_CTRL`, `MMEA0_EDC_MODE`, `MMEA0_ERR_STATUS`, and `MMEA0_MISC2`: clock-gating overrides, EDC mode/enables, error status flags, response-order disablement, timeout, and reorder-discard tuning.
- `MMEA1_DRAM_*`: client-to-group maps for CIDs 0-31, group-to-VC maps, lazy response countdown/enablement, CAM combine and reorder controls, page burst settings, and per-group DRAM priority controls.
- `MMEA1_ADDRNORM*` and `MMEA1_ADDRDEC*`: DRAM address base/limit/offset normalization, hole/trichannel settings, address decoder bank/misc/hash/harvest settings, and duplicated decoder instance fields for chip-select base, mask, config, address/column selection, and row-map selection.
- `MMEA1_IO_*`: IO client-to-group maps, combine flush masks, group burst controls, priority aging/queuing/fixed/urgency fields, per-CID urgency masks, and priority quantum thresholds.

Several fields legitimately include repeated `MASK` tokens, such as `CID6_MASK_MASK`, because the hardware field name itself contains `MASK`; parsers must not collapse these names by blindly stripping suffixes.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. The range continues a `MMEA0` IO urgency-mask register started in the previous chunk.
2. It completes the visible `MMEA0` arbitration, SDP, performance, error, DSM, clock, and misc field definitions.
3. It starts the `MMEA1` mirror block with DRAM grouping/priority and address decode definitions.
4. It moves through `MMEA1` IO grouping/priority and SDP/performance/error definitions.
5. It stops in the middle of the `MMEA1_DSM_CNTL` field list.

Runtime sequencing, locking, polling, and read-modify-write behavior live in consumers outside this generated header. Downstream code is expected to pair a field's `_MASK` macro with its matching `__SHIFT` macro when packing or decoding register values.

## State And Data Model

This header does not store mutable software state. It models MMHUB MMEA hardware register layout as compile-time constants.

The represented hardware state includes:

- Per-client priority and urgency policy for DRAM and IO traffic, including client-to-group mapping, group-to-VC mapping, aging thresholds, queuing thresholds, fixed priorities, urgency levels, urgency masks, and priority quantum thresholds.
- Address normalization and DRAM address-decoder state for base/limit windows, offsets, address holes, trichannel mapping, bank selection, hashing, harvesting, chip-select base/masks, address selection, column selection, and row-map selection.
- SDP arbitration and credit state for DRAM, GMI, and IO burst limits, read-only VC selection, error/halt request policy, group priority, tag limits, response credits, and per-VC tag/VCC/VCD reserves.
- Performance and diagnostic state, including latency sampler filters, event-selection counters, result-control triggers, EDC counters/modes, error flags, DSM irritator controls, and clock-gating override fields.
- Miscellaneous arbiter/link-manager state such as relative priority mode, response swap/original-data settings, reconnect/idle/halt thresholds, chip-select favoritism, and response ordering/reorder timeout tuning.

Repeated register families encode positional hardware structure. Client maps use `CID0` through `CID31` fields, priority registers use `GROUP0` through `GROUP3`, VC reserve registers use `VC0` through `VC7`, address decoder instances repeat for `ADDRDEC0` and `ADDRDEC1`, and chip-select fields repeat across primary and secondary chip-selects.

## Dependencies And Integration Points

Direct dependencies are limited to the C preprocessor and the surrounding header context opened outside this chunk. Practical integration points are external:

- Matching MMHUB 9.3.0 register offset/address headers are required to locate the MMIO registers named here.
- AMDGPU register helper macros and functions consume these constants for field insertion, extraction, and read-modify-write operations.
- MMHUB initialization, memory routing, address decoding, arbitration/QoS, diagnostics, performance monitoring, EDC handling, and clock/power-management code depend on the exact bit positions matching the ASIC register database.
- Generated tooling must preserve the exact macro names, including duplicated suffix tokens such as `_MASK_MASK`, and must keep each `_MASK` and `__SHIFT` pair synchronized.

No local include directives, type declarations, or call sites are visible in the chunk.

## Risks And Invariants

- Boundary truncation: `MMEA0_IO_WR_PRI_URGENCY_MASK` is incomplete at the start of this chunk, and `MMEA1_DSM_CNTL` is incomplete at the end.
- Mask/shift pairing is the core invariant. A wrong pair can compile cleanly while programming or decoding the wrong hardware bits.
- Repeated-family drift is hard to audit by eye. `MMEA0` and `MMEA1`, DRAM and IO, read and write, `ADDRDEC0` and `ADDRDEC1`, and primary versus secondary chip-select groups are similar but not interchangeable.
- Generated-header edits are high risk. These constants likely come from an ASIC register database; hand edits or regeneration from the wrong source can break memory routing, QoS, error handling, or diagnostics without causing C build failures.
- Full-width and packed fields require careful handling. Counters and address/hash/config payloads may use wide masks, while EDC counters pack many 2-bit fields into one register.
- Field names containing `MASK` are not typos. Tools that infer field names by suffix stripping can mis-handle macros such as `MMEA1_IO_RD_PRI_URGENCY_MASK__CID31_MASK_MASK`.
- This chunk alone cannot establish reset values, legal value ranges, required write ordering, or whether reserved bits must be preserved; those constraints must be checked against hardware documentation or driver call sites.

## Unresolved Cross-Chunk References

- Lines before 4746 contain the `MMEA0_IO_WR_PRI_URGENCY_MASK` group comment, all `CID*_MASK__SHIFT` definitions, and masks for `CID0_MASK` through `CID5_MASK`.
- Lines after 7097 contain the rest of `MMEA1_DSM_CNTL`, including GMI DSM shift fields and the mask definitions for the register.
- Earlier chunks contain the file header, include guard opening, and preceding MMHUB 9.3.0 register-field families.
- Later chunks contain the continuation of `MMEA1` diagnostic/control field definitions and the eventual header guard close.
- Register offsets, reset/default values, and generated-source metadata are outside this `*_sh_mask.h` line range.
- Driver consumers that perform actual MMIO reads/writes, enforce ordering, handle locking, or interpret error/performance counters are outside this chunk.
