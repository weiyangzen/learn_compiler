## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is the tail of an AMDGPU ASIC register offset header for GC 10.3.0 hardware. It contains only preprocessor constants: symbolic register names mapped to numeric offsets, plus `_BASE_IDX` constants for the visible MMIO-style `mmSDMA3_RLC*` registers. There is no executable logic here.

Purpose: provide compile-time register address definitions used by AMD GPU driver code to read/write hardware registers without hard-coded numeric literals.

Important symbols/configuration:
- `mmSDMA3_RLC5_*`, `mmSDMA3_RLC6_*`, `mmSDMA3_RLC7_*`: SDMA3 RLC queue/register sets for ring-buffer control, base pointers, read/write pointers, indirect buffer state, doorbells, context status, preemption, CSA addresses, AQL control, watermarking, and mid-command data/control.
- Every visible `mmSDMA3_RLC[5-7]_*_BASE_IDX` is `2`, indicating these offsets belong to base index group 2 in the register access scheme used elsewhere by AMDGPU macros.
- `ix*` constants define indexed-register offsets grouped by comments:
  - `gccacind`: graphics core CAC/power/stall-pattern controls, counters, weights, accumulators, override registers, and LUT update/status registers.
  - `secacind`: shader engine CAC control/override registers.
  - `spmglbind`: global SPM sample-delay registers for CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/ATCL2/VML2/SDMA/GL2/EA/CHC paths.
  - `spmind`: shader-engine SPM sample-delay registers, especially per-SA and per-WGP TA/TD/TCP sample-delay offsets.
  - `grtavfsind`: sequential `ixRTAVFS_REG0` through `ixRTAVFS_REG165`.
  - `spiind`: `ixSA_WGP_BLK_ID`.
  - `sqind`: SQ debug/wave state registers such as `ixSQ_WAVE_STATUS`, PC, instruction, scratch, TTMP, `EXEC`, and interrupt words.
  - `didtind`: DIDT throttle/stall/EDC controls and counters for SQ, DB, TD, and TCP blocks.
- The file ends with `#endif`, so the include guard and earlier register blocks are outside this chunk.

Dependencies and integration role:
- This header depends only on the C preprocessor.
- It is likely included by AMDGPU GC 10.3.x driver implementation files and register accessor macros that combine register offsets with base-index metadata.
- The `mm*` and `ix*` prefixes distinguish direct/register-space offsets from indexed-register offsets; callers must use the correct access path.

Risks:
- These constants are hardware ABI: changing values or names can break register programming, diagnostics, power management, scheduling, or debug tooling.
- The repeated SDMA RLC blocks are highly pattern-based; copy/paste or generation errors would be hard to detect at compile time.
- Some symbols alias the same offset intentionally or at least visibly, e.g. `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`; users must know whether aliases represent different interpretations of the same register.
- This chunk lacks field masks/shifts, so consumers need companion headers for bit-level semantics.

Study notes:
- Treat this as generated or vendor-derived register-map data, not hand-authored driver logic.
- When tracing usage, search for exact symbols such as `mmSDMA3_RLC6_RB_CNTL`, `ixSQ_WAVE_STATUS`, or `ixDIDT_TCP_CTRL0`.
- For compiler/codegen study, this file is relevant as a large macro namespace and hardware ABI surface, but it contains no parsing, IR, or algorithmic implementation.
