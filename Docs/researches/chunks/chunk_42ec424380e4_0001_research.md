# Chunk Research: chunk_42ec424380e4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`
Line range: 1-2516

## Purpose And Format

This chunk is the first part of an AMDGPU Graphics Core 9.2.1 register offset header. It is not executable C logic; it is a preprocessor API that maps generated register symbolic names to numeric register offsets and a matching `_BASE_IDX` selector.

The chunk starts with the AMD permissive license and opens the include guard `_gc_9_2_1_OFFSET_HEADER`. The guard is not closed inside this range because the source file continues through later chunks.

The dominant line shape is:

```c
#define mmREGISTER_NAME           0x....
#define mmREGISTER_NAME_BASE_IDX  0
```

Observed in this range:

- 1209 register-offset macros with names beginning `mm`.
- 1209 matching `*_BASE_IDX` macros, all set to `0`.
- Address block comments identify register decoder groups and the hardware base address for each group.
- The first visible offset macro is `mmSQ_DEBUG_STS_GLOBAL 0x0309`.
- The range ends at `mmCP_DFY_STAT 0x1021`, two register pairs into the `gc_cppdec` block.

## API Surface Visible In This Chunk

The exported API is a flat set of C preprocessor constants consumed by AMDGPU driver code and generated register access helpers. The constants provide register identifiers, not bit masks or field definitions. Bitfield details are expected to live in companion `*_sh_mask.h` or other ASIC register headers.

Address blocks visible in this chunk are:

- Initial SQ debug status aliases before any address-block comment: `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, and `mmSQ_DEBUG_STS_GLOBAL3`.
- `gc_grbmdec` at base address `0x8000`: GRBM control/status, power, soft reset, read/write error, trap, scratch, fence, and graphics-control registers.
- `gc_cpdec` at base address `0x8200`: command processor status, busy/stalled counters, MEC/ME/PFP/CE state, ring read/write pointers, queue thresholds, ROQ/STQ/MEQ stats, preemption, ucode, DMA, PFP/ME/MEC debug, GDS programming, interrupt, ring buffer, indirect-buffer, HQD, semaphore, VMID, and RLC/interrupt queue registers.
- `gc_padec` at base address `0x8800`: PA scissor/window, scan, clip, stereo, guard-band, primitive, multi-VGT, and geometry/distribution controls.
- `gc_sqdec` at base address `0x8c00`: SQ config, GPR resource management, debug state, wave execution controls, instruction decode aliases, thread-trace controls/words/tokens, shader arbiter controls, and SQC cache/debug registers.
- `gc_shsdec` at base address `0x9000`: shader stage resource and user-data registers for LS/HS/ES/GS/VS/PS plus VGT/PA/SPI shader-stage integration controls.
- `gc_tpdec` at base address `0x9400`: texture processor cache, addressing, status, performance, and debug controls.
- `gc_gdsdec` at base address `0x9700`: GDS VMID, config, atomics, memory base/size, and ordered-wave controls.
- `gc_rbdec` at base address `0x9800`: color buffer, depth buffer, blend, shader mask, render-backend debug, and backend reset/status registers.
- `gc_ea_gceadec2` at base address `0x9c00`: graphics client EA/GC address translation, VM fault, ATC/UTCL2 request, and cache invalidation controls.
- `gc_rmi_rmidec` at base address `0x9e00`: RMI/MC/RLC write-back, performance, and flush controls.
- `gc_utcl2_atcl2dec` at base address `0xa000`: ATC/VML2 status, request credit, fault debug, and clock gating controls.
- `gc_utcl2_vml2pfdec` at base address `0xa100`: VM L2 prefetch walker counters, request credits, VMID status, retry, and debug controls.
- `gc_utcl2_vml2vcdec` at base address `0xa200`: VM L2 virtual-context page table base/start/end, protection fault, context control, TLB control, walker controls, cache invalidation, PASID, VMID fault, bank select, and XNACK controls for contexts 0 through 15.
- `gc_utcl2_vmsharedpfdec` at base address `0xa590`: VM shared prefetch address, VMID, request, fault, and status controls.
- `gc_utcl2_vmsharedvcdec` at base address `0xa600`: VM shared virtual-context invalidation and protection-fault controls.
- `gc_ea_gceadec` at base address `0xa800`: graphics EA client status, performance, memory system controls, GCR, TCI/TCC/TCA/ATC/TCP/SQC/TC invalidate paths, clock gating, and debug controls.
- `gc_tcdec` at base address `0xac00`: L2/texture cache channel controls, debug counters, cache-watch registers, perf counters, and TCC state.
- `gc_shdec` at base address `0xb000`: SPI config, shader format controls, PS/VS/GS/ES/HS/LS user data, common shader user data, and compute dispatch/program/user-data registers.
- `gc_cppdec` at base address `0xc080`: only `mmCP_DFY_CNTL` and `mmCP_DFY_STAT` appear before the chunk boundary.

The largest visible macro families by prefix are SPI, VM, GCEA, SQ, CP, and COMPUTE, reflecting that this chunk covers shader front-end, VM, cache/EA, command processor, and compute-dispatch register ranges.

## Control Flow

There is no runtime branching, function call graph, or data-flow transformation inside this chunk. The effective control flow is at compile time:

1. A C or C++ translation unit includes this header directly or through an ASIC register aggregation header.
2. The include guard prevents duplicate macro definitions within one preprocessing unit.
3. Driver code uses symbolic constants such as `mmCP_RB_RPTR` or `mmCOMPUTE_PGM_LO` in register access macros or tables.
4. Register helper code combines the offset macro with the corresponding `_BASE_IDX` macro and ASIC-specific base-address tables to form MMIO or packet register addresses.

Ordering still matters for maintainability and generated-diff review. The file is grouped by decoder address block and mostly follows increasing register offsets within each block, with intentional gaps and aliases where the hardware map has reserved ranges or multiple symbolic names for one offset.

## State And Invariants

The state encoded here is the GC 9.2.1 hardware register layout known to the AMDGPU driver:

- Every visible register offset macro has a same-name `_BASE_IDX` macro immediately nearby, and all visible base indices are `0`.
- Register offsets are literal hexadecimal constants, usually 16-bit-looking register indices rather than full byte addresses.
- Address block comments provide the decoder base address but are comments only; downstream code must not rely on the comments being machine-readable unless a generator/parser explicitly does so.
- Some duplicate offsets are intentional aliases, not necessarily defects. Visible examples include `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both at `0x01c0`, many SQ instruction decode aliases at `0x037f`, and SQ thread-trace word variants sharing `0x03b0` or `0x03b1`.
- The macro namespace is global after inclusion. There are no enums, structs, typed constants, or `static inline` helpers to constrain usage.
- The include guard starts in this chunk but the closing `#endif` is outside this line range.

## Dependencies

Visible dependencies are mostly implicit:

- The header depends on the Linux DRM AMDGPU register-access convention where generated `mm*` offset names and `*_BASE_IDX` values are consumed by macros such as register read/write helpers elsewhere in the driver.
- It is part of the ASIC-specific register tree under `drivers/gpu/drm/amd/include/asic_reg/gc`, so consumers must select it only for hardware matching GC 9.2.1.
- Register field names, masks, shifts, and semantic decoding are not present in this chunk; users need companion headers for bit interpretation.
- The generated constants must stay synchronized with firmware/hardware documentation and with adjacent GC 9.2.1 register headers.
- Build dependencies are limited to the C preprocessor. This chunk introduces no include directives and declares no symbols that require linking.

## Risks

- A wrong numeric offset can make the kernel read, write, reset, or poll the wrong hardware register. The risk is higher for power, reset, VM fault, cache invalidation, ring, preemption, and compute dispatch registers visible in this range.
- Alias registers are easy to "deduplicate" incorrectly. Shared offsets may encode different access contexts or documentation names, so mechanical cleanup can break driver readability or generated-code compatibility.
- The uniform `_BASE_IDX 0` pattern is an invariant for this chunk, but later chips or blocks may use different base-index handling. Consumers should not infer whole-driver behavior from this chunk alone.
- Because this is a global macro header, name collisions are possible if included with incompatible ASIC headers in the same translation unit.
- The comments carry important address-block context but are not enforced by the compiler. If a generator emits an offset under the wrong block comment, code may still compile while hardware access is wrong.
- This range ends in the middle of `gc_cppdec`; any analysis limited to this chunk underreports CP debug/DMA/queue programming registers that continue immediately afterward.

## Unresolved Cross-Chunk References

- Lines 2517-4990, in `chunk_a01d605d67df_0002`, continue the `gc_cppdec` block starting with `mmCP_DFY_ADDR_HI`, `mmCP_DFY_ADDR_LO`, and `mmCP_DFY_DATA_*`. The `gc_cppdec` API cannot be summarized completely from this chunk.
- Later chunks are needed to see whether any `_BASE_IDX` value differs from `0` elsewhere in the same file.
- Later chunks are needed for the closing include guard and the full set of address blocks after `gc_cppdec`.
- Companion register mask/shift headers are not part of this chunk, so bit-level semantics for the listed offsets remain unresolved.
