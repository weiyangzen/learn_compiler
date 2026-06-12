# Chunk Research: chunk_82e9100bc62b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 21924-24645

## Scope

This chunk is a generated-style AMD GC 9.4.3 shift/mask register header slice. It contains C preprocessor `#define` constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of `CB_COLOR3_DCC_CONTROL` mask definitions, continues through complete color-buffer target groups for `CB_COLOR4` through `CB_COLOR7`, enters several address blocks (`xcd0_gc_gfxudec`, `xcd0_gc_gccanedec`, `xcd0_gc_perfddec`, `xcd0_gc_utcl2_*`, and `xcd0_gc_perfsdec`), and ends inside the `GRBM_PERFCOUNTER0_SELECT` block. The first and last register groups are therefore partial and require neighboring chunks for full local completeness.

The visible macro API has 2,103 `#define` lines: 1,054 `__SHIFT` constants and 1,049 `_MASK` constants. The five-count difference comes from the chunk starting with trailing masks from a prior register group and ending after shifts plus only part of the masks for `GRBM_PERFCOUNTER0_SELECT`.

## APIs And Data Defined

- The public API surface is macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode bit positions, for example `CP_DMA_ME_COMMAND__BYTE_COUNT__SHIFT`, `SQ_THREAD_TRACE_MODE__CAPTURE_MODE__SHIFT`, and `CP_PERFMON_CNTL__PERFMON_STATE__SHIFT`.
- `_MASK` macros encode the corresponding bit masks, usually as 32-bit `L` suffixed hexadecimal constants such as `0xFFFFFFFFL`, `0x0000FFFFL`, or narrow field masks.
- Simple full-register fields use a single shift/mask pair, often at shift `0x0` with mask `0xFFFFFFFFL`. Examples include many counter low/high registers, scratch registers, base registers, and data payload registers.
- Address low registers commonly enforce alignment by shifting at bit 2 or bit 3 and masking low address bits off, for example `CP_EOP_DONE_ADDR_LO`, `CP_STREAM_OUT_ADDR_LO`, `CP_APPEND_ADDR_LO`, and semaphore address low registers.

Major visible register families:

- Color buffer render-target state: trailing `CB_COLOR3_DCC_CONTROL` masks plus full `CB_COLOR4`, `CB_COLOR5`, `CB_COLOR6`, and `CB_COLOR7` base/base-ext, attrib2, view, info, attrib, DCC control, CMASK, FMASK, clear words, DCC base, and DCC base-ext fields. These define surface dimensions, slice/mip view, format/number type/component swap, DCC enable/compression controls, sample/fragment metadata, swizzle modes, resource type, and 256-byte-aligned metadata addresses.
- Command processor and graphics user-data/decode state under `xcd0_gc_gfxudec`: EOP done/fence addresses and data, streamout address and controls, primitive/statistics counters, scratch registers, append/fence registers, PFP/ME atomic preop registers, semaphore wait/signal registers, CP DMA source/destination/control/command registers, coherency base/size/control/status registers, indirect buffer offsets/bases/sizes, completion status, metadata base addresses, indirect draw/dispatch/index addresses, GDS backup addresses, and sample/coherency status.
- Front-end and geometry/raster state: `GRBM_GFX_INDEX`, VGT ring/index/instance/streamout/tessellation fields, WD buffer bases, `IA_MULTI_VGT_PARAM`, line stipple state, screen extent and trap-screen registers, and stereo X state.
- Shader/thread-trace and cache control: `SQ_THREAD_TRACE_*` base/size/mask/token/perf/control/mode/write-pointer/status/high-water/counter/userdata definitions plus `SQC_CACHES` and `SQC_WRITEBACK`.
- Depth, GDS, and SPI control: DB occlusion/Z-pass counters, GDS read/write/burst/atomic/GWS/OA fields, and SPI configuration plus wave limit controls.
- GC CANE error status under `xcd0_gc_gccanedec`: fatal/correctable/uncorrectable status fields, address validity, memory ID, ECC/parity flags, error info, and error counters.
- Performance data registers under `xcd0_gc_perfddec`: low/high counter data for CP, GRBM, shader engine, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA/TD/TCP/TCC/TCA, CB, DB, RLC, RMI, ATC L2, VM L2, and L2TLB counters, plus CP latency statistic data.
- Performance select/control registers under `xcd0_gc_perfsdec`: CP counter select fields for CPG/CPC/CPF, `CP_PERFMON_CNTL`, TC performance counter windows, latency stat selectors, draw object/window controls, and the beginning of `GRBM_PERFCOUNTER0_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data used by C code and macros that compose register values.

Typical consuming flow:

1. A GC 9.4.3 source file includes `gc_9_4_3_offset.h` for register offsets and `gc_9_4_3_sh_mask.h` for bit fields.
2. Driver code writes or updates a register by combining a field value with the visible `__SHIFT` and `_MASK` macros, often through AMDGPU helper macros that clear a mask and insert a shifted value.
3. MMIO writes then program hardware state such as color-buffer descriptors, CP coherency/DMA commands, SQ thread tracing, GDS atomics, SPI scheduling controls, or performance monitor selection.
4. MMIO reads use the same masks and shifts to decode status, counters, errors, and completion bits.

The register values defined here can alter driver behavior indirectly by changing how consumers pack or unpack hardware fields. A wrong shift or mask can make an otherwise correct register access program a different bit field.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define bit-level ABI contracts between the Linux AMDGPU/KFD driver and GC 9.4.3 hardware registers.
- Consumer-visible state includes render target/color-compression setup, CP fences and events, streamout statistics, scratch state, semaphore signaling/waiting, DMA operations, cache coherency operations, indirect buffer bookkeeping, shader thread trace capture, GDS atomic/global-wave-sync resources, SPI scheduler behavior, error reporting, and performance counter collection.
- Many field pairs describe write-sensitive hardware state. Examples include `CP_COHER_CNTL` cache action bits, `CP_DMA_*_COMMAND` command bits, `GDS_ATOM_*` atomic operation controls, `SQ_THREAD_TRACE_MODE`, and performance monitor enable/state fields.
- Many other field pairs describe readback state: performance counter low/high data, CP completion/status, DB occlusion/Z-pass counts, CANE error status, and GDS atomic/OA readback registers.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; this chunk supplies fields, not register addresses.
- Direct in-tree includes of this header are visible in:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`
- The constants depend on AMD's generated ASIC register database for GC 9.4.3. This file is not self-validating and should be regenerated from the same source as the offset/default headers rather than hand-edited.
- Consumers also depend on AMDGPU register access and field helper macros in the wider driver tree, such as helpers that use `REG_SET_FIELD`/`REG_GET_FIELD`-style token pasting with `__SHIFT` and `_MASK` names.
- Similar macro names exist in other ASIC generation headers. The same register or field name in another generation may have different fields or masks, so cross-generation reuse must include the correct header for the active IP version.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Any shift or mask change can silently corrupt MMIO field packing or unpacking.
- Macro spelling is part of the API. Token-pasting consumers require exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.
- Shift/mask pairs must remain coherent. A mask must correspond to the shifted field width and position; mismatched pairs can pass compilation while corrupting only the affected field.
- Full-register masks such as `0xFFFFFFFFL` are common and intentional. They should not be simplified or treated as suspicious duplicates.
- Fields named `UNUSED`, `RESERVED`, or `OBSOLETE` are still part of the generated register layout. Removing them may break consumers that preserve or intentionally clear those bits.
- Address fields with low-bit alignment masks, such as `ADDR_LO` or `BASE_256B`, must preserve their shifts and masks because they encode hardware alignment requirements.
- Repeated indexed families (`CB_COLOR4` through `CB_COLOR7`, performance counters, VGT/PA screen extents, GDS atomic/read pairs) are intentionally regular. Copy/paste or regeneration errors can be hard to notice because surrounding groups compile with nearly identical shapes.
- This chunk is not standalone complete: it begins after `CB_COLOR3_DCC_CONTROL` shifts and some masks, and ends before all `GRBM_PERFCOUNTER0_SELECT` masks are visible.

## Unresolved Cross-Chunk References

- Lines before 21924 contain the start of `CB_COLOR3_DCC_CONTROL` and likely the earlier `CB_COLOR0` through `CB_COLOR3` groups needed to compare all render-target slots.
- Lines after 24645 contain the rest of `GRBM_PERFCOUNTER0_SELECT`, subsequent GRBM performance select blocks, and later register fields in the same generated header.
- The offset values for every register named here are outside this chunk in `gc_9_4_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Default/reset values, where available, are outside this chunk in related default headers or hardware documentation.
- The actual programming sequences for CP DMA, coherency, SQ thread trace, GDS atomics, CANE error handling, and performance counters live in AMDGPU/KFD source files outside this chunk.
