## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMD DRM MMHUB 9.4.1 register bitfield header. It contains only C preprocessor `#define`s for field shifts and masks, with comments naming each hardware register block. The visible byte range starts mid-definition and ends mid-`MMEA6_SDP_VCC_RESERVE1`, so it is only a partial view of the file.

Important symbol families:

- `MMEA6_DRAM_*`: DRAM arbitration/page-burst/priority controls, including read/write CAM control, priority aging, queuing, fixed priority, urgency, and quantum thresholds.
- `MMEA6_GMI_*`: GMI client-to-group maps, group-to-VC maps, lazy accumulation, CAM controls, page burst, urgency masking, and read/write priority controls.
- `MMEA6_ADDRNORM*`: address normalization base/limit/offset ranges, DRAM/GMI hole controls, non-power-of-two channel config, and global hash interleave controls.
- `MMEA6_ADDRDEC*`: address decode configuration for DRAM/GMI, bank hashing, chip-select base/mask/config/select fields, column selectors, row/rank selectors, and harvest-force bits.
- `MMEA6_IO_*`: IO client grouping, combine-flush timers, group burst limits, urgency masking, and priority controls.
- `MMEA6_SDP_*`: SDP arbitration, final burst limits, priority assignment, credits, tag reserves, and VC credit reserves.

The dominant pattern is paired `__SHIFT` and `_MASK` macros for each bitfield, for example `FIELD__SHIFT 0x10` plus `FIELD_MASK 0x00FF0000L`. Multi-client maps pack 16 two-bit CIDs per 32-bit register, split across `MAP0` for `CID0..CID15` and `MAP1` for `CID16..CID31`. Group-based priority fields commonly use four groups with 3-bit coefficients, while threshold/page-burst fields commonly use four 8-bit lanes.

There are no functions, structs, includes, or build logic visible here. The dependency surface is the C preprocessor and downstream AMDGPU/MMHUB code that writes or reads MMIO registers using these constants. This file’s integration role is ABI/hardware-description support: it gives driver code stable symbolic names for packing and extracting register fields without hard-coded bit arithmetic at call sites.

Risks are mostly hardware-definition risks. A wrong shift or mask silently programs the wrong bits, which can affect memory routing, arbitration, priority, or address decoding. The macros are untyped and many masks use an `L` suffix, so callers must handle integer widths carefully, especially around high-bit masks like `0x80000000L` and `0xFFFFFFFF`-style fields. The repetitive generated structure also makes manual edits risky; DRAM/GMI/IO and read/write variants look nearly identical but are not always semantically interchangeable.

Study notes: read names from right to left: register block, register name, field, then whether it is a shift or mask. `ADDRNORM` describes coarse address ranges and interleave/hole behavior; `ADDRDEC` describes how physical address bits map into DRAM concepts such as banks, rows, columns, ranks, and chip selects. `SDP` appears to arbitrate final traffic classes and credits across DRAM/GMI/IO paths. Since this is a partial chunk, confirm surrounding register address definitions and include guards in other chunks before treating it as a complete header.
