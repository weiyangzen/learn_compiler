# Chunk Research: chunk_ea96e2d935fe_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_1_sh_mask.h`
Line range: 2339-4778

## Scope

This chunk is a generated-style AMD MMHUB 9.1 register field header section. It contains only C preprocessor macros defining bit shifts and masks for hardware register fields. There are no functions, types, executable statements, or local includes in this line range.

The range starts at `DAGB0_WR_CNTL_MISC`, continues through the end of the `DAGB0` write/control/performance/reserved mask block, enters `addressBlock: mmhub_ea_mmeadec`, defines most of the `MMEA0` mask block, and ends partway through `MMEA1_DRAM_RD_CLI2GRP_MAP0`.

## APIs and Definitions

The public surface in this chunk is a large set of `#define` constants using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field, generally expressed as an unsigned long-style hex literal with `L` suffix.

Major register families covered:

- `DAGB0_*`: write-side credits, client pending status, control/misc fields, FIFO and credit fullness, performance counters, and `DAGB0_RESERVE0` through `DAGB0_RESERVE101`.
- `MMEA0_DRAM_*`: DRAM read/write client-to-group maps, group-to-VC maps, lazy timing, CAM control, page burst, priority age/queueing/fixed/urgency/quantum registers.
- `MMEA0_ADDRNORM_*`: base/limit/offset/hole normalization fields, including address-range validity, legacy MMIO hole enable, interleave settings, destination fabric ID, and high-address offset controls.
- `MMEA0_ADDRDEC*`: bank and miscellaneous decode config, DRAM hash controls, harvest enable, chip-select base/mask/config/select, column select, and row/RM select fields for address-decode instances 0 and 1.
- `MMEA0_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst limits, and priority controls including large urgency mask registers for CIDs.
- `MMEA0_SDP_*`: SDP arbitration, final arbitration, DRAM/IO priority, credit limits, tag reserve, VCC/VCD reserve, and request control fields.
- `MMEA0_MISC`, `MMEA0_MISC2`, `MMEA0_LATENCY_SAMPLING`: arbitration behavior, link-manager thresholds, sampler target selection, VC sampling masks, chip-select group swapping, and burst limits.
- `MMEA0_PERFCOUNTER*`: low/high result fields and performance counter config/control fields.
- `MMEA0_EDC_*`, `MMEA0_DSM_*`, `MMEA0_CGTT_CLK_CTRL`, `MMEA0_ERR_STATUS`: error detection/correction counts and modes, DSM single-write/error-injection controls, clock-gating override controls, and SDP response error status.
- `MMEA1_DRAM_RD_CLI2GRP_MAP0`: begins at the end of the chunk but is incomplete here.

## Control Flow

There is no runtime control flow in this chunk. Consumers use these macros in other C sources to construct, mask, shift, read, or write MMHUB register fields. The only logical structure is the generated ordering by register block:

1. Complete `DAGB0` masks.
2. `addressBlock: mmhub_ea_mmeadec` marker.
3. `MMEA0` DRAM, address decode, IO, SDP, misc, perf, EDC/DSM, clock, and error status masks.
4. Start of the next repeated block, `MMEA1`.

## State and Data Model

This header models hardware register state, not software-owned state. Important modeled state includes:

- Credit and pending-state fields for DAGB write/client paths, including storage/EA/IO credits, TLB credits, data burst credits, atomic/OSD credits, FIFO empty/full masks, and busy vectors.
- Virtual-channel and client mapping state, especially `CID*_GROUP`, `GROUP*_VC`, priority, urgency, reserve, and readonly-VC fields.
- Address normalization and decode state: base/limit ranges, interleave geometry, DRAM hole settings, chip-select enables and base addresses, address masks, row/column/bank/RM selectors, and hash/XOR controls.
- Arbitration and QoS state: burst limits, read/write switch behavior, priority modes, age thresholds, queueing behavior, urgency mask fields, and quantum fields.
- Diagnostics and reliability state: performance counter selection/control, latency sampling, EDC count/mode fields, DSM single-write controls, error injection controls, and error status/clear bits.
- Clock/power behavior fields in `MMEA0_CGTT_CLK_CTRL`, including on/off delays and soft override bits.

Reserved DAGB registers are represented as full-width `RESERVE` fields with mask `0xFFFFFFFFL`; these should be treated as opaque unless other chunks or hardware docs provide semantics.

## Dependencies

This chunk depends on external consumers to supply register addresses and access helpers. The names here are masks and shifts only; address constants are expected from companion AMD asic register headers such as offset/address files for `mmhub_9_1`.

Likely consumers include AMDGPU MMHUB setup, memory-system initialization, performance counter code, RAS/EDC handling, and debug tooling that uses the `REG_SET_FIELD`/`REG_GET_FIELD` style macros common in AMD kernel code. Those helpers are not defined in this chunk.

The `MMEA0` and `MMEA1` prefixes indicate repeated hardware instances. Correct use depends on matching these masks with the corresponding instance-specific register addresses from adjacent headers/chunks.

## Risks

- These macros are hardware-contract constants. Any manual edit can silently corrupt register programming, causing memory routing failures, arbitration/QoS regressions, hangs, bad performance counter reads, or broken error handling.
- Several fields are full-width or near-full-width masks (`BUSY`, `RESERVE`, address masks, hash masks). Consumers must avoid assuming signed arithmetic or narrow integer types when combining them.
- Shift/mask pairs must stay synchronized. A wrong shift with a correct-looking mask can produce valid C but invalid hardware writes.
- The chunk includes reserved registers and diagnostic/error-injection controls. Accidentally exposing or programming these outside intended init/debug/RAS paths could destabilize hardware.
- The end of the chunk cuts `MMEA1_DRAM_RD_CLI2GRP_MAP0` mid-register, so generated parsing or documentation merging must combine with the next chunk before treating the `MMEA1` block as complete.

## Unresolved Cross-Chunk References

- Earlier chunks likely contain the beginning of the overall header, include guards, preceding register families, and possibly the start of related `DAGB0` definitions before `DAGB0_WR_CNTL_MISC`.
- Companion offset/address headers are required to map these field masks to actual MMIO register addresses.
- Later chunks are needed for the remainder of `MMEA1_DRAM_RD_CLI2GRP_MAP0` and the rest of the `MMEA1` block.
- Semantics for reserved fields, enumerated field values, reset values, and legal programming sequences are not visible in this chunk.
