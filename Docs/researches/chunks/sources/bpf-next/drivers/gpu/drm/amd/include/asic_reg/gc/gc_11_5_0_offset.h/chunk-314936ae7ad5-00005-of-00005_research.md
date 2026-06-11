## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

This chunk is the tail of a generated-style AMD GPU register offset header for the GC 11.5.0 block. It defines numeric offsets for SQ wave debug/state registers, then closes the header guard with `#endif`.

Important visible symbols:

- `ixSQ_WAVE_IB_DBG1`
- `ixSQ_WAVE_FLUSH_IB`
- `ixSQ_WAVE_FLAT_SCRATCH_LO`
- `ixSQ_WAVE_FLAT_SCRATCH_HI`
- `ixSQ_WAVE_HW_ID1`
- `ixSQ_WAVE_HW_ID2`
- `ixSQ_WAVE_POPS_PACKER`
- `ixSQ_WAVE_SCHED_MODE`
- `ixSQ_WAVE_IB_STS2`
- `ixSQ_WAVE_SHADER_CYCLES`
- `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`
- `ixSQ_WAVE_M0`
- `ixSQ_WAVE_EXEC_LO`
- `ixSQ_WAVE_EXEC_HI`

The offsets are simple preprocessor constants, mostly in the `0x010d`-`0x011d` range for wave instruction/debug/status registers and `0x026c`-`0x027f` for temporary/vector execution state registers. There are no functions, types, includes, or runtime logic in this visible section.

Dependencies are implicit: consumers must include this header and use these `ix*` register index constants with AMDGPU register access helpers elsewhere. This file itself has no visible dependency except the surrounding header guard, whose opening is outside this chunk.

Integration role: these constants provide ABI/hardware-facing register identifiers for AMD GPU driver code, likely used by debug, trap, shader, or wavefront inspection paths that need stable symbolic names instead of raw offsets.

Risks and study notes:

- The first visible line is truncated and only shows `0x0109`; its macro name is unavailable in this chunk and should not be assumed.
- These values are hardware-contract constants. Any incorrect edit can break low-level GPU register access.
- The `TTMP`, `EXEC`, `M0`, scratch, and wave status names indicate this area is relevant when studying shader wavefront state capture/debugging.
- Because this appears generated or vendor-supplied, changes should usually come from the upstream register definition source rather than hand edits.
