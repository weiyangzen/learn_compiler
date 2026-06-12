# Chunk Research: chunk_ae19bf372381_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 2369-4745

## Scope

This chunk is a generated MMHUB 9.3.0 shift/mask header slice. It is data-only preprocessor content: 2,174 visible `#define` lines and no functions, structs, enums, inline helpers, or executable C statements.

The range starts inside the tail of `DAGB1_RD_CNTL_MISC`, continues through the `DAGB1` read/write DAGB decoder field definitions, enters the `mmhub_ea_mmeadec` address block at `MMEA0`, and ends inside `MMEA0_IO_WR_PRI_URGENCY_MASK`. The visible macros define bit shifts and bit masks for register fields; register offsets and base indexes live in matching offset headers outside this chunk.

## APIs And Data Defined

- The exported API is a large set of C preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros hold field lsb positions, usually as small hexadecimal constants such as `0x0`, `0x5`, `0x1f`.
- Mask macros hold the corresponding field masks with `L` suffixes, including full-width masks such as `0xFFFFFFFFL`.
- `DAGB1` coverage includes read TLB credits, read pending status registers, write client controls `DAGB1_WRCLI0` through `DAGB1_WRCLI15`, write global controls, GMI/write address/write data controls, output/client/VC max burst and lazy timer fields, clock-gating controls, credit pools, data/misc credits, pending-status bitmaps, FIFO/credit fullness status, performance counters, and reserve registers.
- `DAGB1_WRCLI*` registers repeat a common per-client field layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL` repeat a virtual-channel credit and limiter layout: storage credit, EA credit, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD.
- `DAGB1_*_CGTT_CLK_CTRL` definitions cover clock-gating timing and override bits for write, L1 TLB write, and ATC VM write paths.
- `MMEA0_DRAM_*` coverage includes DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation timing, CAM controls, page burst controls, group priority age/queue/fixed/urgency coefficients, and quantum-priority threshold registers.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*` coverage defines address normalization, DRAM hole control, bank/channel/chip-select/rank-mask selection, address hash, harvest enable, two address decoder instances (`ADDRDEC0` and `ADDRDEC1`), chip-select base/mask/config/select fields, column select fields, and rank-mask select fields.
- `MMEA0_IO_*` coverage includes IO read/write client-to-group maps, combine-flush timers, group burst limits, read/write priority age/queue/fixed/urgency coefficients, and urgency mask bits for client IDs.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed at compile time by MMHUB/GMC code that reads, writes, or updates hardware registers through generated register names.

The implied consuming flow is:

1. A source file includes the MMHUB 9.3.0 offset and shift/mask headers.
2. Register-access helpers select a register offset from the matching `mmhub_9_3_0_offset.h` constants.
3. Field helpers use the `__SHIFT` and `_MASK` constants from this header to pack, mask, extract, or update individual bitfields.
4. The resulting values are sent through MMIO register read/write/update paths.

Incorrect constants here do not alter C branch structure directly, but they can change hardware behavior by causing consumers to program the wrong bits within a valid register.

## State And Data Effects

- This chunk has no mutable software state and performs no reads or writes by itself.
- Consumer-visible state is hardware register state in MMHUB DAGB and MMEA blocks.
- `DAGB1` fields affect arbitration and flow-control state: virtual-channel assignment, read/write credit accounting, bandwidth windows, urgency thresholds, OSD limiting, lazy timers, max burst limits, clock gating, pending/busy status reporting, FIFO/credit fullness status, and performance counter configuration/results.
- `MMEA0_DRAM_*` and `MMEA0_IO_*` fields affect memory-client grouping, group-to-virtual-channel mapping, request accumulation/flush behavior, priority aging/queuing/fixed/urgency policy, and per-client urgency masks.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*` fields describe physical address normalization and DRAM decode state: address ranges, fabric destination, interleave configuration, DRAM hole handling, bank/channel/chip-select/rank-mask interpretation, column selection, row selection, hashing, and harvest overrides.
- Full-width `BUSY`, `RESERVE`, and counter masks indicate registers that are treated as packed bitmap/status or raw value fields by consumers.

## Dependencies

- This header is guarded by `_mmhub_9_3_0_SH_MASK_HEADER`, opened earlier in the file and closed later outside this chunk.
- The matching register-offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`; this chunk only defines field positions and masks.
- Consumers typically include this generated header indirectly through MMHUB/GMC implementation code and use AMD register helper macros such as SOC15-style read/write/update helpers.
- Nearby MMHUB variants such as `mmhub_2_0_0_sh_mask.h` contain closely related `MMEA0_ADDRDEC*` field layouts, but this file is the MMHUB 9.3.0 contract and should not be mechanically substituted with another ASIC version.
- A repository search did not show direct textual inclusion of `mmhub_9_3_0_sh_mask.h` in the visible source subset, but related DAGB fields such as `DAGB1_WRCLI*` are consumed by MMHUB/GMC code paths in other ASIC versions and by golden register settings.

## Risks And Invariants

- The core invariant is exact generated bitfield fidelity. A one-bit shift or mask error can silently program the wrong hardware field.
- Every field normally appears as a paired `__SHIFT` and `_MASK` macro. Chunk-local validation must account for the requested range starting and ending inside register blocks.
- Repeated register families must keep identical field layouts where intended: `DAGB1_WRCLI0..15`, `DAGB1_WR_VC0..7`, read/write DRAM priority groups, read/write IO priority groups, and `ADDRDEC0`/`ADDRDEC1`.
- `CID0..CID31` fields use dense one-bit or two-bit packing patterns. Off-by-one mistakes in these series would compile cleanly but route or mask the wrong client.
- Several masks intentionally cover high bits or the whole 32-bit register, for example `0xFFFFFFFFL`, `0xFFFFF000L`, and `0x80000000L`; signedness assumptions in consumers should treat these as register-width bit patterns.
- Address decode fields are high risk because they describe memory topology. Bad base, mask, select, hash, or interleave field definitions can cause incorrect memory routing rather than an obvious compile failure.
- Reserve registers are still part of the macro API. Removing or renaming them can break token-pasting users even if they look semantically inert.
- Manual edits to generated headers risk divergence from the ASIC register database; regeneration or cross-checking against the source register spec is safer than hand modification.

## Unresolved Cross-Chunk References

- Lines before 2369 contain the start of `DAGB1_RD_CNTL_MISC`, including its shift definitions and first masks. This chunk starts at the remaining masks for that register.
- Lines before this range also contain earlier `DAGB1` read-side virtual-channel/client definitions and all earlier `DAGB0` definitions, which are needed to compare read/write symmetry across DAGB instances.
- Lines after 4745 contain the remaining `MMEA0_IO_WR_PRI_URGENCY_MASK__CID6..CID31_MASK_MASK` macros and the subsequent IO quantum-priority registers.
- Register offsets, base indexes, and absolute address calculation are outside this chunk in matching offset/base headers and SOC15 register infrastructure.
- The actual code paths that program these fields are outside this chunk, so runtime sequencing requirements, reset defaults, and safe update ordering cannot be established from this range alone.
