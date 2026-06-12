# Chunk Research: chunk_b9455572a28d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 12410-12418

## Scope

This chunk is the final part of the generated GC 12.1.0 register-offset header. It defines the last visible SQ wave indirect register selector constants and then closes the header guard:

- `ixSQ_WAVE_TTMP13` = `0x0279`
- `ixSQ_WAVE_TTMP14` = `0x027a`
- `ixSQ_WAVE_TTMP15` = `0x027b`
- `ixSQ_WAVE_M0` = `0x027d`
- `ixSQ_WAVE_EXEC_LO` = `0x027e`
- `ixSQ_WAVE_EXEC_HI` = `0x027f`
- `#endif` closes `_gc_12_1_0_OFFSET_HEADER`, opened near the top of the file.

## APIs And Data Exposed

The chunk exposes C preprocessor macros only. There are no functions, structs, enums, or inline helpers. The `ix*` naming marks these as indirect register indices used with SQ wave debug/inspection paths rather than MMIO register offsets paired with `_BASE_IDX` macros.

The public API surface is compile-time substitution: including `gc/gc_12_1_0_offset.h` makes these symbolic indices available to GC 12.1 driver code. Known direct consumers in this tree include `gfx_v12_1.c`, which passes `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, and `ixSQ_WAVE_M0` into `wave_read_ind()` while building type-4 wave debug data.

## Control Flow

This chunk has no runtime control flow. Its effect is during preprocessing and compilation:

1. Consumers include `gc/gc_12_1_0_offset.h`.
2. References to these `ixSQ_WAVE_*` names expand to numeric selector values.
3. Runtime code uses the expanded constants as indices for SQ indirect wave reads, typically through writes to `regSQ_IND_INDEX` followed by reads from `regSQ_IND_DATA`.
4. The final `#endif` terminates the file's include guard.

## State And Semantics

These macros describe hardware state locations inside a selected shader wave:

- `TTMP13` through `TTMP15` are trap temporary register slots in the wave state block. No direct amdgpu consumer was visible in the searched driver code for these three specific symbols, but they complete the contiguous `TTMP` register group begun in earlier lines.
- `M0` names the wave's `M0` register selector. In GC 12.1 usage, `gfx_v12_1_read_wave_data()` reads it into the debug wave-data buffer after instruction-buffer debug state.
- `EXEC_LO` and `EXEC_HI` name the low and high halves of the wave execution mask. `gfx_v12_1_read_wave_data()` records both halves as part of the wave snapshot.

The chunk does not allocate or mutate software state. It is authoritative metadata for hardware register indexing; correctness depends on matching the GC 12.1.0 hardware specification.

## Dependencies

Upstream dependencies visible from the chunk:

- The header guard `_gc_12_1_0_OFFSET_HEADER` must have been opened before this tail section.
- Earlier chunks define the surrounding `ixSQ_WAVE_*` constants, including `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP12` and other wave state selectors.
- Runtime consumers depend on SQ indirect access helpers and registers outside this chunk, including `wave_read_ind()`, `regSQ_IND_INDEX`, and `regSQ_IND_DATA`.

Downstream include dependencies visible in the tree:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`

## Risks

- Offset accuracy is critical. A wrong `ixSQ_WAVE_EXEC_*` or `ixSQ_WAVE_M0` value would silently read the wrong wave register and corrupt debug, trap, or diagnostic output.
- `ixSQ_WAVE_M0` is `0x027d` here, while several older GC headers in the tree use `0x027c`. Code must keep using the generation-specific included header instead of assuming a universal `M0` index across all GC generations.
- The `TTMP13`-`TTMP15` symbols have no visible direct amdgpu use in the searched code, so breakage could appear only through less common debug, firmware, generated-table, or out-of-tree consumers.
- Because the chunk closes the include guard, deleting or moving the final `#endif` would affect the entire header's parseability rather than only these last six macros.

## Unresolved Cross-Chunk References

- The complete `TTMP` sequence and surrounding SQ wave selector layout are defined in earlier chunks; this chunk only shows its final entries.
- The include guard opening and file-level generation context are outside the requested line range.
- `wave_read_ind()` and the SQ indirect register programming sequence are implemented in consumer source files, not in this header.
- The hardware source of truth for why GC 12.x places `M0` at `0x027d` rather than the older `0x027c` value is not visible in this chunk.
