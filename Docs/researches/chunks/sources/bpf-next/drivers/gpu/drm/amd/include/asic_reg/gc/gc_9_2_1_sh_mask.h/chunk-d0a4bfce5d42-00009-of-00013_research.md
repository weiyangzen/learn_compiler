## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GFX9.2.1 register bitfield mask/shift header. It provides C preprocessor constants for packing and unpacking 32-bit GPU register fields, not executable logic. The visible portion starts mid-definition around `CB_COLOR2_ATTRIB2` and continues through color buffer, command processor, graphics pipeline, thread trace, GDS, and performance counter register fields.

Important symbol groups:

- `CB_COLOR2_*` through `CB_COLOR7_*`: color buffer target register fields for base addresses, extended address bits, mip dimensions, view slice ranges, format/number type/component swap, blending controls, DCC compression controls, CMASK/FMASK/DCC bases, and clear words.
- `CP_*`: command processor fields for EOP completion, fences, streamout/stat counters, DMA source/destination/control, coherency operations, indirect buffers, scratch registers, append buffers, semaphore wait/signal, draw/dispatch/index indirect addresses, and completion status.
- `VGT_*`, `IA_*`, `WD_*`, `PA_*`: graphics frontend and primitive assembly state such as primitive/index type, vertex index ranges, instance count, transform feedback memory, streamout filled sizes, screen extents, line stipple, and trap-screen controls.
- `SQ_THREAD_TRACE_*`, `SQC_*`: shader queue thread trace configuration, status, token/perf masks, write pointer, buffer control, cache invalidate/writeback fields.
- `GDS_*`: global data share read/write, atomic, ordered append/resource, and counter/register fields.
- `SPI_*`: shader processor interpolator/configuration and wave limit controls.
- `*_PERFCOUNTER*_LO/HI`, `*_PERFCOUNTER*_SELECT`: performance counter data and selector registers for CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA/TD/TCP/TCC/TCA, CB, DB, RLC, RMI, ATC L2, and VM L2 blocks.

The file’s dependency model is macro-only: users include it alongside address headers and helper macros elsewhere in the AMDGPU driver. The constants use the common naming convention:

```c
REGISTER__FIELD__SHIFT
REGISTER__FIELD_MASK
```

Most masks are 32-bit values suffixed with `L`. Address low fields commonly mask alignment bits, for example `*_ADDR_LO` fields start at shift `0x2` or `0x3` with masks like `0xFFFFFFFCL` or `0xFFFFFFF8L`, indicating required alignment. High address fields are often limited to `0x0000FFFFL` or `0x000000FFL`, matching the visible hardware field width rather than a full 64-bit address.

Integration role: this header is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code likely uses them when emitting command packets, programming render targets, setting up DMA/coherency operations, reading counters, or interpreting status registers. Any mismatch between these masks and the actual ASIC register spec can cause incorrect MMIO writes, broken command submission, bad cache flushes, corrupted render target metadata, or misleading performance data.

Risks and sharp edges:

- The chunk begins mid-file, so include guards, generation comments, and earlier related definitions are not visible.
- Repeated `CB_COLORn_*` blocks are mechanically similar; copy/paste or generation errors would be hard to detect by inspection.
- Several fields are marked `OBSOLETE`, `UNUSED`, or `RESERVED`; driver code should avoid treating these as stable semantic controls unless another source proves they are required.
- Typo-like names such as `Z_PASS_ACITVE` are part of the exposed macro names in this header and must be used exactly if referenced.
- Manual bit composition must apply both shift and mask consistently; using masks without respecting alignment shifts would silently produce invalid register values.

Study notes: read this file as a hardware schema, not as driver behavior. The most useful approach is to map each macro group to the corresponding GPU block: `CB` for color buffer/render target state, `CP` for command processor and synchronization, `VGT/IA/WD/PA` for graphics frontend state, `SQ/SPI` for shader execution and tracing, `GDS` for shared data/atomic resources, and `*_PERFCOUNTER` for profiling infrastructure.
