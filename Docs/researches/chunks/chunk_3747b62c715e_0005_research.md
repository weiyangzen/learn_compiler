# Chunk Research: chunk_3747b62c715e_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`  
Line range: 9948-11375

## Scope

This chunk is the tail of `gc_10_1_0_offset.h`. It contains preprocessor constants for AMD GC 10.1.0 register offsets and base-index selectors, plus address-block comments and the final `#endif` for the header guard. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The chunk contains 1,385 `#define` directives: 990 offset/value macros and 395 `_BASE_IDX` companion macros. Most `mm*` register macros in this chunk use `_BASE_IDX` value `1`; the `ix*` indirect-register macros generally expose only an index value because their address block is selected by an indirect access path.

## API Surface

The exported API is a set of C preprocessor symbols consumed by AMDGPU register-access code and generated register metadata:

- `mmCGTS_*`, `mmCGTT_*`, and related `mm*` macros expose memory-mapped register offsets in the GC power and clock-gating areas. The chunk begins in the middle of the `gc_pwrdec` address block at `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG_BASE_IDX`.
- `mmCP_*`, `mmGRBM_*`, `mmRLC_*`, `mmSDMA0_*`, `mmSDMA1_*`, `mmGCMC_*`, and `mmGCVM_*` expose hypervisor/decode and virtualization-related offsets under `gc_hypdec`, `gc_sdma0_sdma0hypdec`, `gc_sdma1_sdma1hypdec`, and `gc_gcvmsharedhvdec`.
- `ixGC_CAC_*`, `ixSE_CAC_*`, `ixGLB_*`, `ixSE_*`, `ixSQ_*`, and `ixDIDT_*` expose indirect-register indices for CAC, SPM, SQ wave state, and DIDT control/status blocks.
- `_BASE_IDX` companion symbols identify the register base table index expected by AMDGPU `SOC15_REG_OFFSET`-style accessors or similar generated register helpers.

Important address-block boundaries visible in this chunk:

- Lines 9948-10240: continuation of `gc_pwrdec` from the previous chunk, base address `0x3c000`.
- Lines 10241-10502: `gc_hypdec`, base address `0x3e000`.
- Lines 10503-10532: `gc_sdma0_sdma0hypdec`, base address `0x3e200`.
- Lines 10533-10562: `gc_sdma1_sdma1hypdec`, base address `0x3e280`.
- Lines 10563-10754: `gc_gcvmsharedhvdec`, base address `0x3ea00`.
- Lines 10755-11010: `gccacind`, base address `0x0`.
- Lines 11011-11018: `secacind`, base address `0x0`.
- Lines 11019-11076: `spmglbind`, base address `0x0`.
- Lines 11077-11184: `spmind`, base address `0x0`.
- Lines 11185-11232: `sqind`, base address `0x0`.
- Lines 11233-11375: `didtind`, base address `0x0`, followed by the header guard close.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is limited to macro definition:

- A compiler translation unit that includes this header receives symbolic numeric constants for GC 10.1.0 register access.
- Register access semantics are imposed by consumers outside this file, typically by pairing a macro such as `mmRLC_GPU_IOV_VF_ENABLE` with its `_BASE_IDX` macro or by using an `ix*` macro through an indirect register access path.
- The final `#endif` at line 11375 closes the include guard opened earlier in the file.

## State Model

The state represented here is hardware register-map state, not software state:

- `mmCGTS_SA*_*` and `mmCGTT_*` macros model clock-gating or power-control registers for shader arrays, WGPs, CUs, SIMD lanes, TCP/TATD units, SPI, SQ, SX, TD/TA, GL2, CP, RLC, and other GC subblocks.
- `mmCP_*` macros model command-processor microcode, RAM, instruction-cache base, and MES base/bounds registers.
- `mmRLC_*` macros model RLC virtualization, IOV scheduling, doorbell status, timer, firmware checksum, microcode, scratch, IRAM, SRAM, and GTS-offset registers.
- `mmSDMA0_*` and `mmSDMA1_*` macros model hypervisor-visible SDMA firmware, VM context, active function ID, and reset request registers.
- `mmGCMC_*` and `mmGCVM_*` macros model VM/virtual-function shared state, including FB offset/size per VF, MARC base/relocation/length values, IOMMU controls, ATS controls per VF, and active function ID.
- `ixGC_CAC_*` and `ixSE_CAC_*` macros model clock/activity counter configuration, weights, accumulators, overrides, stall/power-break lookup tables, and fixed-pattern performance counters.
- `ixGLB_*` and `ixSE_*` macros model SPM sample-delay taps for global blocks and shader-engine local blocks.
- `ixSQ_*` macros model SQ debug/wave inspection registers such as wave mode, status, trap status, PC, instruction word, TTMP registers, EXEC mask, scratch, XNACK mask, and interrupt word aliases.
- `ixDIDT_*` macros model DIDT controls for SQ, DB, TD, and TCP, including OCP, stall, tuning, release, weight, EDC, throttle, status, overflow, rolling power delta, and PCC performance counters.

## Dependencies and Integration Points

This header depends only on C preprocessing and the include guard defined outside this chunk. Its values are part of the generated AMDGPU ASIC register contract for GC 10.1.0 and are expected to stay consistent with sibling generated headers such as shift/mask definitions and register-name tables for the same IP block.

Downstream dependencies are likely AMDGPU driver code that uses these symbols with MMIO or indirect-register helpers. The distinction between `mm*` and `ix*` naming is important: `mm*` offsets are register offsets in a selected base block, while `ix*` values are indices within an indirect block selected by separate access machinery. Misusing an `ix*` macro as an MMIO offset, or ignoring an `_BASE_IDX` companion macro for `mm*` symbols, would route accesses to the wrong hardware location.

Several symbols intentionally alias the same numeric offset:

- `mmCP_ME_RAM_RADDR` and `mmCP_ME_RAM_WADDR` both map to `0x5816`.
- `mmCP_MES_IC_BASE_LO` and `mmCP_MES_MIBASE_LO` both map to `0x5850`; similar MES IC/DC and MI/MD aliases appear nearby.
- `mmGRBM_CAM_*` and `mmGRBM_HYP_CAM_*` aliases share offsets.
- `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`.

These aliases are part of the register naming contract and should not be deduplicated mechanically without checking consumer expectations.

## Risks

- The chunk starts at line 9948 with `_BASE_IDX` for `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG`, whose value macro is line 9947 in the previous chunk. A merge step must preserve that pair across chunk boundaries.
- The file is generated-style data. Manual edits risk silent hardware access regressions because the compiler will not validate that offsets match the ASIC register specification.
- Repetitive sequential blocks, especially per-VF ranges `VF0` through `VF31` and per-WGP/per-SA clock-gating sequences, are vulnerable to off-by-one or copy/paste drift if regenerated incorrectly.
- Aliased symbols with identical values may look redundant to generic cleanup tools but can encode different access semantics or public names used by consumers.
- `ix*` indirect offsets share a base address comment of `0x0`; their actual access path depends on indirect-index machinery outside this header. Treating the comments as MMIO base addresses would be misleading.
- The final `#endif` means this chunk owns the physical end of the header; truncation or failed merge at this point would break all includers.

## Unresolved Cross-Chunk References

- The `gc_pwrdec` address-block header and base address are above this chunk at lines 9905-9906, so the first 291 macros in this chunk must be interpreted as a continuation of that block.
- Line 9948 is only the `_BASE_IDX` companion for a macro defined at line 9947, outside this chunk.
- The include guard opening and any file-level generated provenance comments are outside this chunk.
- Consumers of these macros, and any matching bitfield shift/mask definitions, are outside this file slice and must be consulted to determine read/write semantics, reset values, field meanings, and whether aliases are used interchangeably or intentionally in different code paths.
