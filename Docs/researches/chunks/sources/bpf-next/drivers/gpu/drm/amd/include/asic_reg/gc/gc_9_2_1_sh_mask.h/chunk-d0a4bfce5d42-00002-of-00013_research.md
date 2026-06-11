## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

Partial chunk of a C preprocessor hardware register field header for AMD GC 9.2.1 shader/graphics blocks. It defines `__SHIFT` and `_MASK` constants for bitfield extraction/encoding; there are no functions, structs, includes, or executable logic visible.

Important symbol groups:
- SQ/SQC: shader queue command/index/data registers, instruction encodings (`SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_MIMG_*`, `SQ_SOP*`, `SQ_VOP*`), thread-trace token layouts, buffer/image/sampler resource descriptor words, scratch/GPR index words, and SQC I/D-cache UTCL1 control/status fields.
- SPI/SX: shader processor interpolator and shader export/debug controls, busy/status flags, CU enable masks, wave lifetime limit/status registers, load-balancer counters, GDS credits, trap-screen base/mask registers.
- TD/TA: texture data/address control, status, scratch, DSM/error-injection, anisotropy/determinism options, FIFO/busy state.
- GDS: global data share config/status, protection-fault reporting, DSM/error-injection controls, watchdog counter.
- DB/RB/GB: depth-buffer debug/configuration, cache policies, FIFO/watermarks, DFSM controls, render-backend redundancy/disable, address configuration, backend map, GPU ID, daisy chain, tile mode fields.

Dependencies are implicit: driver code must combine these macros with register address definitions and register read/write helpers elsewhere. The naming convention encodes register and field names, so consumers can set fields using masks/shifts without duplicating numeric bit layouts.

Integration role is ABI/binary-tooling relevant: these constants describe the hardware-visible bit layout of GPU registers, instruction words, resource descriptors, and trace records. Any userspace-visible debugging, register dumps, firmware interactions, or kernel programming paths that rely on these values need exact compatibility with GC 9.2.1.

Risks:
- This chunk begins and ends mid-file, so surrounding include guards, earlier/later fields, and generated-source provenance are not visible.
- Incorrect masks/shifts can silently program wrong hardware bits.
- Many fields use full-width masks like `0xFFFFFFFFL`; callers must use appropriately sized unsigned types to avoid sign/width surprises.
- Repeated register families such as `GB_TILE_MODE0..10` and `SPI_WF_LIFETIME_STATUS_0..20` are easy to update inconsistently.
- Debug/error-injection fields (`*_DSM_CNTL*`, `*_ENABLE_ERROR_INJECT*`) should be treated as sensitive low-level controls.

Study notes: read this as a hardware schema, not normal C logic. Group by prefix (`SQ`, `SPI`, `TA`, `DB`, `GB`) and pair each `FIELD__SHIFT` with its matching `FIELD_MASK`. For instruction/resource descriptor fields, the macros are useful for understanding binary encodings; for status/debug registers, they identify which bits report busy, fault, cache, arbitration, or performance state.
