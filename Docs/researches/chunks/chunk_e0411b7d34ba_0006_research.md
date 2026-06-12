# Chunk Research: chunk_e0411b7d34ba_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 12443-13625

## Scope

This chunk is the final portion of a generated AMD GPU GC 10.3.0 register-offset header. It starts in the middle of the `mmSDMA3_RLC5_*` register set, covers the remaining `SDMA3` RLC queue offsets for RLC5, all visible RLC6 and RLC7 offsets, then switches to several indirect-index address blocks: `gccacind`, `secacind`, `spmglbind`, `spmind`, an unnamed empty base-address marker, `grtavfsind`, `spiind`, `sqind`, and `didtind`. The chunk ends with the file's closing `#endif`.

## APIs And Register Definitions

The public surface in this chunk is entirely preprocessor macros. There are no functions, structs, enums, inline helpers, or executable statements.

The first section defines MMIO-style `mmSDMA3_RLC*` offsets plus matching `_BASE_IDX` macros. The visible RLC5 portion begins at `mmSDMA3_RLC5_IB_OFFSET` and continues through `mmSDMA3_RLC5_MIDCMD_CNTL`. RLC6 and RLC7 each expose the same queue/control families:

- Ring-buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect-buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Scheduling/context controls: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, `DUMMY_REG`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `RB_WPTR_POLL_ADDR_{HI,LO}`.
- Mid-command scratch/control registers: `MIDCMD_DATA0` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.

All visible `mmSDMA3_RLC*_*_BASE_IDX` macros in this range are literal `2`, tying these offsets to the same register base-index domain used by the surrounding SDMA register tables. Offsets are mostly sequential inside each queue group with documented gaps, such as status/control registers starting after the initial IB block and `MIDCMD_*` registers starting at a later aligned offset.

The `gccacind` block defines `ix*` indirect offsets for global graphics clock/power or activity-counter controls. It includes PCC/PWRBRK stall-pattern controls, EDC stretch counters, `GC_CAC_*` ID/control/override registers, many `GC_CAC_WEIGHT_*` registers for GPU subblocks, `GC_CAC_ACC_*` accumulator registers, `GC_CAC_OVRD_*` override registers, release/stall lookup tables, fixed-pattern performance counters, and `ixHW_LUT_UPDATE_STATUS`.

The `secacind` block is a short shader-engine CAC interface with `ixSE_CAC_ID`, `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`.

The `spmglbind` and `spmind` blocks define SPM sample-delay registers. `spmglbind` covers global blocks such as CPG/CPC/CPF, GDS/GCR/PH/GE/GUS/CHA/CHCG, ATCL2/VML2, SDMA0-3, GL2A, GL2C, EA, CHC, and GE2SE. `spmind` covers per-shader-engine and per-shader-array delays including SPI, SQG, CBR, DBR, PA, SA0/SA1 graphics blocks, GL1A/GL1CG/GL1C, CB/DB/SC/RMI, and WGP-local TA/TD/TCP sample-delay registers.

The `grtavfsind` block defines `ixRTAVFS_REG0` through `ixRTAVFS_REG165`, mapped contiguously from `0x0000` through `0x00a5`. The names do not expose semantics beyond RTAVFS indexed-register numbering.

The `spiind` block contains only `ixSA_WGP_BLK_ID`. The `sqind` block defines shader queue/debug wave-register indices such as `ixSQ_DEBUG_STS_LOCAL`, wave active/idle status, wave mode/status/trap/hardware-id fields, GPR/LDS allocation, PC and instruction registers, flat scratch, TTMP0-15, `M0`, `EXEC_LO`, `EXEC_HI`, and three interrupt-word aliases. `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`.

The `didtind` block defines deterministic throttling or dynamic power-management indexed offsets for SQ, DB, TD, and TCP units. Each unit has repeated control, stall, tuning, weight, EDC threshold/pattern/timer/status/overflow, rolling power delta, and PCC performance-counter registers. The block ends with per-unit stall event counters.

## Control Flow

There is no runtime control flow. The only compile-time flow visible in this range is the linear emission of `#define` constants followed by the final `#endif` closing the header guard that was opened earlier in the file.

Consumers select behavior indirectly by including this header and using the relevant macro names in register read/write helpers. Any actual branching over ASIC versions, queue indices, or address spaces lives in source files that include this generated table, not in this chunk.

## State

This chunk does not allocate or mutate C state. It contributes compile-time symbolic constants to the translation unit:

- `mmSDMA3_RLC*` macros resolve to MMIO register offsets.
- `mmSDMA3_RLC*_*_BASE_IDX` macros resolve to base-index selector `2`.
- `ix*` macros resolve to indirect register indices within the named address blocks, each shown with base address `0x0`.

Because macros are untyped textual substitutions, all semantic state is external: the caller must know which AMDGPU accessor expects an `mm` offset plus base index versus an `ix` indirect index.

## Dependencies

The chunk depends on the surrounding header for the include guard and for context about the preceding address block. It starts mid-`SDMA3_RLC5` sequence, so the initial RLC5 ring-buffer and IB control macros are defined in the previous chunk.

External consumers depend on AMDGPU register-access conventions, especially the split between `mm*` direct MMIO offsets with `_BASE_IDX` companions and `ix*` indirect-index offsets grouped by `addressBlock` comments. The actual base-address tables, register accessors, bitfield masks, and packet programming logic are outside this file.

The address-block comments are generated metadata rather than C declarations. They are useful to readers and code generators, but the compiler only sees independent macro definitions.

## Risks And Edge Cases

- The chunk boundary begins after `mmSDMA3_RLC5_IB_RPTR`, so a merged report must connect these RLC5 definitions with earlier RLC5 queue setup macros to avoid presenting RLC5 as starting at `IB_OFFSET`.
- Direct `mm*` offsets and indirect `ix*` offsets share the same header but are not interchangeable. Accidentally using an `ix*` value with direct MMIO helpers, or an `mm*` value with indexed-register helpers, would target the wrong register space.
- `_BASE_IDX` is uniform for the visible SDMA3 RLC macros, but it is not present for `ix*` indirect registers. Code that mechanically expects a `_BASE_IDX` companion for every register macro must distinguish these families.
- Several offset ranges contain intentional gaps, repeated structures, or aliases. Examples include gaps before status and mid-command registers, the contiguous but opaque `ixRTAVFS_REG*` series, and the three SQ interrupt-word names sharing `0x20c0`. These should not be normalized away as duplicates without checking hardware documentation.
- The unnamed `// base address: 0x0` marker at line 13255 has no adjacent `addressBlock:` comment in this chunk. Treat it as generated formatting noise or a boundary artifact unless another chunk identifies a missing block name.
- This file appears generated from ASIC register descriptions. Manual edits to offsets are high risk because consumers rely on exact hardware numeric values and consistent naming with companion mask/shift headers.

## Unresolved Cross-Chunk References

- The header guard opening, file provenance comments, and any includes or generated-file metadata are above this chunk.
- The beginning of the `SDMA3_RLC5` register family, including `RB_*`, `IB_CNTL`, and `IB_RPTR`, is in the preceding chunk.
- Earlier SDMA instances, earlier RLC queues, and the address block immediately preceding `gccacind` are outside this range.
- Bitfield definitions for these offsets are likely in companion `*_sh_mask.h` headers, not visible here.
- Register accessor call sites that reveal which driver subsystems use `SDMA3_RLC*`, CAC, SPM, RTAVFS, SPI, SQ, or DIDT offsets are outside this chunk.
