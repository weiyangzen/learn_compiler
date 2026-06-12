# Chunk Research: chunk_7295070e136e_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 19703-22217

## Scope

This chunk is a generated AMD GC 11.0.3 register shift/mask header segment. It contains 2,154 preprocessor definitions: 1,076 `__SHIFT` macros and 1,078 `_MASK` macros. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The slice begins inside the `CP_HQD_DEQUEUE_REQUEST` register definition, continues through CP HQD/MQD queue and EOP fields, then covers address blocks `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, `gc_gusdec`, and the start of `gc_gfxdec0`. It ends inside the `PA_SC_VPORT_SCISSOR_10_TL` register field set.

## APIs And Data Defined

- The public API is the macro naming contract `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these constants with matching register address macros from GC 11.0.3 address headers and AMDGPU register helper macros.
- CP/HQD coverage includes DMA/AQL/EOP offload controls, semaphore/message fields, atomic pre-operation payload registers, HQ scheduler/status/control fields, MQD control, EOP base/control/read/write pointers, context-save base/size/offset fields, GDS resource state, HQD error bits, AQL controls, queue write pointers, suspend state offsets, DDID counters, and dequeue status.
- `gc_tcpdec` defines four TCP watchpoint triples: `TCP_WATCH[0-3]_ADDR_H`, `TCP_WATCH[0-3]_ADDR_L`, and `TCP_WATCH[0-3]_CNTL`, exposing address and watch-control fields.
- `gc_gdspdec` defines GDS VMID base/size registers for VMIDs 0-15, GWS and OA ownership/resource registers per VMID, GWS reset bitmaps for resources 0-63, single-resource reset selectors, compute max wave ID, OA reset masks/selectors, CS/GFX context-switch status and counters, shader-stage context-switch counters, and GDS memory clean state.
- `gc_rasdec` defines RAS signature control/mask and signature payload macros for SX, DB, PA, SC, SPI, CB, and BCI blocks.
- `gc_gusdec` defines GUS IO and DRAM QoS/arbitration knobs: combine flush controls, read/write priority age rates, age coefficients, queuing, fixed priority, urgency coefficients/modes, quantum priority tables, group burst controls, SDP arbitration/VC/credit/tag/VCC/VCD reserves, miscellaneous controls, latency sampling, error status, SDP backdoor credits, SDP enable, and L1 channel/SA counters.
- `gc_gfxdec0` begins with depth-buffer, scissor, coherent destination, texture address, color target, and viewport state. Visible groups include `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, depth/stencil/HTILE base and format registers, DB RMI L2 policy controls, `TA_BC_BASE_ADDR`, coherent destination bases, screen/window/clip/scissor/edge-rule fields, `CB_TARGET_MASK`, `CB_SHADER_MASK`, generic scissors, and viewport scissor pairs 0-9 plus the top-left fields of viewport scissor 10.

## Control Flow

There is no local control flow. This header contributes compile-time constants only.

Runtime control flow lives in AMDGPU GC 11.0.3 code that includes this header, notably `amdgpu/imu_v11_0_3.c`, `amdgpu/gfxhub_v3_0_3.c`, and `amdgpu/gfx_v11_0_3.c`. Those files choose when to read, write, or update hardware registers; this chunk only supplies the bit positions and masks used to isolate fields.

## State And Data Effects

- The chunk has no software state and performs no mutations by itself.
- CP/HQD/MQD macros indirectly affect compute queue scheduling, dequeue/suspend behavior, context save/restore layout, EOP handling, semaphore/message handling, queue error reporting, and AQL/packet pointer state when used by register writes.
- TCP watch macros indirectly affect texture/cache watchpoint address matching and control.
- GDS macros indirectly affect per-VMID GDS/GWS/OA allocation, global wave-sync resource resets, OA pipe resets, context-switch counters, and GDS memory-clean sequencing.
- RAS macros expose signature collection and masking state for reliability/error-detection flows.
- GUS macros indirectly affect IO/DRAM arbitration, priority aging, urgency, credits, backdoor credit programming, latency sampling, error reporting, and L1 traffic counters.
- DB/PA/CB macros indirectly affect depth/stencil compression, clear/copy/decompress paths, HTILE and Z/S memory bases, L2 cache policy, render target write masks, scissor/clip rectangles, viewport scissors, edge rules, and coherent destination base programming.

## Dependencies

- The shift/mask definitions depend on matching GC 11.0.3 register address definitions elsewhere in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/`; this file does not define MMIO offsets.
- Consumers depend on AMDGPU register helper conventions that pair these macros with generated register lists and address macros. The macro names are intentionally global C preprocessor symbols.
- The chunk assumes 32-bit register fields and preserves `L`-suffixed hexadecimal masks such as `0xFFFFFFFFL` and `0x80000000L`.
- Many field families are repeated across AMD GC generations, but bit layouts are ASIC-specific. The visible GC 11.0.3 layout should not be substituted with similar-looking `gc_11_0_0`, `gc_11_5_0`, or older GCA/GC headers without checking the generated source data.
- The address-block comments are metadata for human/generated organization only; they do not create namespaces or affect preprocessing.

## Risks And Invariants

- Bitfield integrity is the core invariant. Each `_MASK` must match its corresponding `__SHIFT` and hardware field width; an incorrect mask can silently overwrite neighboring hardware state in read/modify/write paths.
- Chunk boundary risk: lines 19703-19708 are the tail of `CP_HQD_DEQUEUE_REQUEST`; its comment and first shift definitions are before this chunk.
- Chunk boundary risk: line 22217 ends after `PA_SC_VPORT_SCISSOR_10_TL__TL_X_MASK`; the remaining `PA_SC_VPORT_SCISSOR_10_TL` masks and subsequent viewport scissor registers are outside this chunk.
- Repeated indexed patterns are easy to corrupt mechanically. Examples include VMID 0-15 GDS base/size/GWS/OA definitions, GWS resources 0-63, TCP watch 0-3, GUS priority quantum tables, L1 channel/SA counters, cliprect 0-3 pairs, and viewport scissor pairs.
- Reserved and `UNUSED` fields are still part of the ABI-like register layout. Dropping them can change how generated helper code preserves reserved bits or validates full-register masks.
- Macros for high bits use signed-looking long constants on some platforms, but this generated kernel header expects the existing `L` suffix and mask style. Type-normalization rewrites could alter preprocessor arithmetic or warning behavior.
- Because the symbols are not C namespaced, including multiple ASIC generation mask headers in the same translation unit can cause macro redefinition conflicts if build structure is wrong.

## Unresolved Cross-Chunk References

- The start of `CP_HQD_DEQUEUE_REQUEST` and the immediately preceding CP HQD IQ timer/read-pointer context are before line 19703.
- The rest of `PA_SC_VPORT_SCISSOR_10_TL`, `PA_SC_VPORT_SCISSOR_10_BR`, and viewport scissors 11+ are after line 22217.
- The file-level license, include guard opening, and earlier address blocks are outside this chunk.
- Matching register address macros and any generated register-list tables are outside this line range, so this report cannot map the field macros to concrete MMIO offsets.
- Actual runtime programming sequences, ordering requirements, lock/context constraints, and hardware validation are in AMDGPU driver code and silicon documentation outside this generated header slice.
