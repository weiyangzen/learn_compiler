# Chunk Research: chunk_16cdf3f82eed_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 9972-10002

## Scope

This chunk is the final slice of the generated GC 11.5.0 register-offset header. It is inside the `sqind` address block introduced just before this range, whose visible base address is `0x0`, and it defines SQ wave indirect-register offsets from `ixSQ_WAVE_FLUSH_IB` through `ixSQ_WAVE_EXEC_HI`. The chunk ends with the blank trailer and the closing `#endif` for `_gc_11_5_0_OFFSET_HEADER`.

The content is data-only C preprocessor API. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements in this range.

## APIs And Data Defined

- Defines SQ wave indirect register selector constants:
  - `ixSQ_WAVE_FLUSH_IB 0x010e`
  - `ixSQ_WAVE_FLAT_SCRATCH_LO 0x0114`
  - `ixSQ_WAVE_FLAT_SCRATCH_HI 0x0115`
  - `ixSQ_WAVE_HW_ID1 0x0117`
  - `ixSQ_WAVE_HW_ID2 0x0118`
  - `ixSQ_WAVE_POPS_PACKER 0x0119`
  - `ixSQ_WAVE_SCHED_MODE 0x011a`
  - `ixSQ_WAVE_IB_STS2 0x011c`
  - `ixSQ_WAVE_SHADER_CYCLES 0x011d`
  - `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`, covering `0x026c` through `0x027b`
  - `ixSQ_WAVE_M0 0x027d`
  - `ixSQ_WAVE_EXEC_LO 0x027e`
  - `ixSQ_WAVE_EXEC_HI 0x027f`
- These are `ix` constants rather than `reg` or `mm` constants. They are selector indexes for the SQ indirect register path, not direct MMIO offsets with `*_BASE_IDX` companions.
- The visible paired field definitions are not in this file; the matching field masks and shifts are in `gc_11_5_0_sh_mask.h`, including `SQ_WAVE_HW_ID1`, `SQ_WAVE_HW_ID2`, `SQ_WAVE_POPS_PACKER`, `SQ_WAVE_SCHED_MODE`, `SQ_WAVE_IB_STS2`, `SQ_WAVE_SHADER_CYCLES`, `SQ_WAVE_TTMP*`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_*`.
- Line 10002 closes the include guard opened at the top of the file, making this range responsible for the syntactic completion of the generated header.

## Control Flow

There is no runtime control flow inside this chunk. Consumers use these constants to select wave-state registers through the SQ indirect access mechanism.

The typical consuming flow is:

1. Driver code selects a shader-array/SIMD/wave context through surrounding GFX selection helpers.
2. It writes an SQ indirect index register, with the `ixSQ_WAVE_*` value placed in the index field.
3. It reads or writes the SQ indirect data register to retrieve or modify per-wave state.

For example, GFX wave dump paths in neighboring generation code read constants such as `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_HW_ID1`, `ixSQ_WAVE_HW_ID2`, `ixSQ_WAVE_IB_STS2`, `ixSQ_WAVE_M0`, and `ixSQ_WAVE_SCHED_MODE` through `wave_read_ind(...)`. This chunk therefore affects runtime behavior indirectly by providing the numeric selectors used by those register-access helpers.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- The constants describe hardware-visible wave state:
  - execution masks: `EXEC_LO` and `EXEC_HI`
  - hardware identity and queue context: `HW_ID1` and `HW_ID2`
  - instruction-buffer and scheduling state: `FLUSH_IB`, `IB_STS2`, `SCHED_MODE`, `POPS_PACKER`, and `SHADER_CYCLES`
  - scratch and temporary registers: `FLAT_SCRATCH_LO`, `FLAT_SCRATCH_HI`, and `TTMP0` through `TTMP15`
  - scalar special state: `M0`
- Consumers may read these selectors for diagnostics, wave dumps, debugger support, hang analysis, or KFD/GFX state capture. A write-capable consumer could also alter wave state if it uses an indirect write path, though this chunk only provides numeric selectors.

## Dependencies

- The file-level include guard is `_gc_11_5_0_OFFSET_HEADER`; this chunk closes it.
- The preceding context defines the `sqind` address block and earlier SQ wave selectors such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, `ixSQ_WAVE_IB_DBG1`, and others that are commonly read with the constants in this chunk.
- The companion field definition file is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`, especially the `SQ_WAVE_*` field masks around its matching tail section.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc/gc_11_5_0_offset.h` and `gc/gc_11_5_0_sh_mask.h`; other GFX-generation code shows the expected indirect access pattern for these macro names.
- Hardware access depends on generated register definitions outside this chunk for SQ indirect index/data registers, such as `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and field masks like `SQ_IND_INDEX__INDEX__SHIFT`.

## Risks And Invariants

- Numeric selector fidelity is the main invariant. Any change to these values can make wave dumps or indirect wave-state accesses read the wrong SQ register.
- These selectors are ASIC-generation-specific. Similar names exist in other GC offset headers, but not every generation assigns identical values. For example, `ixSQ_WAVE_M0` is `0x027d` here, while some older generated headers use `0x027c`.
- The `TTMP0` through `TTMP15` sequence is contiguous in this chunk and should remain ordered from `0x026c` through `0x027b`; off-by-one edits would silently corrupt temporary-register indexing assumptions.
- `EXEC_LO` and `EXEC_HI` are adjacent at `0x027e` and `0x027f`; consumers usually treat them as a low/high pair for a 64-bit execution mask.
- Because there are no `*_BASE_IDX` companions for `ix` selectors, tooling that expects direct-register `reg`/`mm` pairs must not report these as missing base-index macros.
- The final `#endif` is structurally important. Removing or moving it would break inclusion of the generated header even though it is not tied to a register definition.

## Unresolved Cross-Chunk References

- The opening include guard, license, and all earlier GC 11.5.0 register blocks are outside this chunk.
- The `sqind` address-block marker and earlier SQ wave selector definitions appear immediately before this line range, so this chunk is not independently self-describing without prior context.
- Field-level interpretation depends on `gc_11_5_0_sh_mask.h`; this chunk only provides selector offsets.
- Absolute access mechanics depend on SQ indirect index/data register definitions and the GFX helper code that selects the target wave, SIMD, shader array, XCC, and thread.
- The authoritative generated register database is not present in the chunk, so the reason for gaps such as `0x011b`, `0x011e`-`0x026b`, and `0x027c` cannot be proven from this range alone.
