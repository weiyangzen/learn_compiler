# Chunk Research: chunk_b1d64c6fb319_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`  
Line range: 5889-7275

## Scope

This chunk is the final chunk of `gc_10_3_0_default.h`. It contains C preprocessor `#define` constants for GC 10.3.0 register reset/default values, starting in the tail of the `mmSDMA3_*` block and continuing through several indirect address blocks: `gccacind`, `secacind`, `spmglbind`, `spmind`, `grtavfsind`, `spiind`, `sqind`, and `didtind`. The chunk ends with the file's closing `#endif`.

There are no functions, structs, enums, inline helpers, loops, or runtime branches in this range. The exported surface is a large set of macro names ending in `_DEFAULT`, each expanding to a 32-bit hexadecimal literal.

## APIs And Exports

- `mmSDMA3_*_DEFAULT` macros cover SDMA3 engine defaults visible from this chunk. The range begins with top-level SDMA3 defaults such as `mmSDMA3_EA_DBIT_ADDR_INDEX_DEFAULT`, `mmSDMA3_TLBI_GCR_CNTL_DEFAULT`, `mmSDMA3_CLOCK_GATING_REG_DEFAULT`, status/scratch/timestamp defaults, and then exports queue-context groups.
- `mmSDMA3_GFX_*_DEFAULT`, `mmSDMA3_PAGE_*_DEFAULT`, and `mmSDMA3_RLC0_*_DEFAULT` through `mmSDMA3_RLC7_*_DEFAULT` provide default values for SDMA3 graphics, page, and RLC ring contexts. Each context repeats the same register-shape family: ring buffer control/base/read pointer/write pointer, write-pointer polling control/address, indirect-buffer control/base/size/offset/read pointer, skip/context/status/doorbell/watermark/CSA/preempt/dummy/AQL/minor-pointer/mid-command registers.
- `ixPCC_*`, `ixPWRBRK_*`, `ixEDC_*`, `ixGC_CAC_*`, `ixRELEASE_*`, `ixSTALL_*`, `ixFIXED_PATTERN_*`, and `ixHW_LUT_UPDATE_STATUS_DEFAULT` belong to `// addressBlock: gccacind`. These are clock/activity-control and power-break/stall-pattern defaults plus a large GC CAC weight/accumulator/override table.
- `ixSE_CAC_*_DEFAULT` belongs to `// addressBlock: secacind`, exposing a small per-shader-engine CAC ID/control/override group.
- `ixGLB_*_SAMPLEDELAY_DEFAULT` belongs to `// addressBlock: spmglbind`, exporting global SPM sample-delay defaults for CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/CHC/ATCL2/VML2/SDMA/GL2/EA blocks.
- `ixSE_*_SAMPLEDELAY_DEFAULT` belongs to `// addressBlock: spmind`, exporting per-SE and per-SA sample-delay defaults, including SA0/SA1 WGP-specific TA/TD/TCP sample delays.
- `ixRTAVFS_REG0_DEFAULT` through `ixRTAVFS_REG165_DEFAULT` belong to `// addressBlock: grtavfsind`. These are sequential register defaults for the RTAVFS indexed block, with a long alternating pattern followed by nonzero tuning constants near the end.
- `ixSA_WGP_BLK_ID_DEFAULT` belongs to `// addressBlock: spiind`.
- `ixSQ_WAVE_*_DEFAULT` and `ixSQ_INTERRUPT_WORD_*_DEFAULT` belong to `// addressBlock: sqind`, exporting shader queue wave/debug state defaults, temporary register defaults, execution mask defaults, and interrupt word defaults.
- `ixDIDT_SQ_*_DEFAULT`, `ixDIDT_DB_*_DEFAULT`, `ixDIDT_TD_*_DEFAULT`, and `ixDIDT_TCP_*_DEFAULT` belong to `// addressBlock: didtind`, exporting dynamic-inductive-droop/throttling default controls for SQ, DB, TD, and TCP units. The block also ends with per-unit `ixDIDT_*_STALL_EVENT_COUNTER_DEFAULT` macros.

These macros are intended as include-time constants for other AMDGPU register tables or initialization code. Because they are preprocessor definitions, consumers see them by including this header; there is no symbol linkage.

## Control Flow

This chunk has only declarative macro definitions and address-block comments. There is no executable control flow. The only compile-time structure is:

1. Continue a preexisting SDMA3 default macro sequence from an earlier chunk.
2. Define repeated SDMA3 queue-context default groups for GFX, PAGE, and RLC0-RLC7.
3. Switch between indexed register address blocks using comments generated as `// addressBlock: ...`.
4. Emit families of `_DEFAULT` macros for each block.
5. Close the include guard with `#endif` at line 7275.

Ordering is still semantically important for generated-header review and merge validation: the sequence groups register defaults by hardware address block and by register-family order. Downstream code normally refers to macros by name rather than by scanning order, but regeneration diffs and table consistency checks may assume the generated ordering remains stable.

## State And Data Model

The state represented here is hardware reset/default register state for the AMD GC 10.3.0 ASIC register set. The data model is simple but dense:

- Macro name pattern: `<register_name>_DEFAULT`.
- Macro value pattern: unsigned hexadecimal register default literal, mostly 32-bit values.
- Register namespace prefix distinguishes access path and block:
  - `mm*` for memory-mapped register names, here the tail of `mmSDMA3`.
  - `ix*` for indexed register names, here CAC/SPM/RTAVFS/SPI/SQ/DIDT blocks.
- Comment markers identify address blocks but do not affect compilation.

Important state families visible in the chunk:

- SDMA3 queue state: Most per-queue defaults are zero, but control/status defaults encode nonzero reset values. Examples include ring controls using `0x80840000` for GFX/PAGE and `0x80040000` for RLC queues, write-pointer polling controls using `0x00403000`, indirect-buffer controls using `0x00000100`, context status values such as `0x00000005` for GFX and `0x00000004` for PAGE/RLC contexts, dummy register defaults of `0x0000000f`, and AQL controls of `0x00004000`.
- GC CAC state: `ixGC_CAC_CNTL_DEFAULT` is nonzero, many weight macros use `0x00010001` or `0x00000001`, accumulator and override registers default to zero, and lookup/performance-counter defaults are zero. This block models power/activity accounting baselines across many graphics subblocks.
- SPM sample-delay state: Global and shader-engine sample-delay defaults are all zero in this chunk, creating a clear generated table of delay slots without enabling offsets by default.
- RTAVFS state: `ixRTAVFS_REG0` through `ixRTAVFS_REG127` alternate between `0x01000000` on even-numbered registers and zero on odd-numbered registers. Registers 128-165 include several nonzero tuning/default constants, including `REG134`, `REG135`, `REG136`, `REG138`, `REG144`, `REG146`, `REG147`, `REG149` through `REG159`, `REG161`, and `REG162`.
- SQ wave state: All visible wave, temporary, execution, and interrupt-word defaults are zero.
- DIDT state: SQ/DB/TD/TCP control groups share common defaults for `CTRL0`, `CTRL1`, `CTRL2`, stall control, tuning, auto-release, stall patterns, EDC controls, and counters. TCP differs from SQ/DB/TD in `CTRL_OCP_DEFAULT`, using `0x0000ffff` where the other three visible units use `0x000000ff`.

## Dependencies

This chunk depends on the outer header context for:

- The include guard opened in an earlier line and closed by the `#endif` at line 7275.
- The generated naming convention shared with earlier chunks of `gc_10_3_0_default.h`.
- Corresponding register offset/name headers in the same AMDGPU ASIC register tree, usually included by driver code alongside default-value headers. This chunk only provides defaults; it does not define register addresses or field masks.
- Consumers in AMDGPU GC/IP initialization and register-table code that include this header and use exact macro names.

There are no local include directives or direct C dependencies in this range.

## Risks And Fragility

- This file is likely generated from hardware register specifications. Manual edits to a single macro value can silently change GPU initialization or power-management behavior without compiler warnings.
- The SDMA3 queue-context groups are highly repetitive. Copy/paste or generator drift can create one-off mismatches between GFX/PAGE/RLC queues, especially for nonzero defaults such as ring controls, context status, write-pointer polling, IB control, dummy register, and AQL control.
- The `ixRTAVFS_REG*` sequence is opaque by name. Nonzero values near the tail cannot be understood from this chunk alone, so incorrect changes may not be obvious during review.
- Address-block comments are nonsemantic to the compiler but important for human and generated-table structure. Moving macros across block comments can mislead maintainers even if the C preprocessor accepts the file.
- The final `#endif` belongs to an include guard outside this chunk. Any chunk merge that drops or duplicates it will break compile behavior for the entire header.
- The `ixDIDT_*` groups are almost identical but not completely identical; TCP's `CTRL_OCP_DEFAULT` differs from SQ/DB/TD. A mechanical normalization pass could accidentally erase that unit-specific default.
- Since all exports are macros, duplicate definitions from other generated headers or earlier chunks would be caught only as preprocessor redefinition warnings/errors depending on build flags and include order.

## Unresolved Cross-Chunk References

- The start of this chunk is not the start of the SDMA3 section. Earlier `mmSDMA3_*` base/control/default macros and possibly SDMA0-SDMA2 default blocks are in previous chunks and are needed to compare SDMA instance symmetry.
- The file's include guard name and any header-level comments/licensing are outside this chunk. The closing `#endif` at line 7275 can only be fully interpreted with the first chunk.
- Corresponding register address and bitfield headers are not in this file chunk. Meaning for values such as `0x40180454`, `0x80840000`, CAC weights, RTAVFS tail constants, and DIDT control fields requires cross-file research in the matching `gc_10_3_0_offset.h`, `gc_10_3_0_sh_mask.h`, or generated register specification sources.
- The merge report should verify whether chunk 0002 ends immediately before `mmSDMA3_EA_DBIT_ADDR_INDEX_DEFAULT` or whether the SDMA3 top-level block is split across chunks in a way that needs a continuity note.
- The chunk report does not mark checklist state. `Docs/researches/chunk_manifest.tsv` and `Docs/researches/blueprint_checklist.md` still require the main/guard workflow to reconcile this output.
