## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.4.3 shader/SPI blocks. It contains only C preprocessor constants, mostly paired `__SHIFT` and `_MASK` definitions for extracting or composing fields in 32-bit hardware registers and packed SQ instruction/resource words.

Important visible symbol groups include:

- `SQ_*`: shader queue/control definitions for UTCL1 fault/retry/PRT status, FED interrupt status, shader trap base/memory addresses, debug controls, indirect register indexing, SQ commands, timestamps, EDC counters, thread trace token formats, wave execution address words, buffer/image/sampler resource descriptors, scratch descriptors, and many instruction encodings such as `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VOP*`.
- `SQC_*`: shader cache control/status and EDC/error reporting definitions, including DSM/error-injection controls, instruction/data cache UTCL1 controls, UE/CE EDC status words, and cache fault status.
- `LDS_*`, `SP0_*`, `SP1_*`: repeated UE/CE error status layouts for LDS and shader processor instances.
- `SX_*`: export/debug block fields, including busy/debug status.
- `SPI_*`: shader processor interpolator/dispatch-related controls, EDC counters, busy flags, CU enable masks, wave lifetime controls/status, load-balance counters, GDS credits, export/scoreboard buffer sizing, and active wave counters.

Dependencies are implicit rather than expressed: consumers include this header to avoid hard-coded bit positions when programming or decoding AMDGPU MMIO/register state. The constants are intended to be combined with other register-address headers and normal AMDGPU helpers/macros that shift, mask, read, and write register values. No functions, structs, includes, or conditional compilation are visible in this chunk.

The integration role is ABI/binary-tooling-relevant: these definitions encode the hardware contract for GC 9.4.3 registers and packed GPU instruction/resource formats. Driver code, debug tooling, fault handling, performance tracing, and register dump decoders depend on exact masks and shifts matching silicon documentation.

Risks and caveats:

- This is a partial file view: it begins mid-definition and ends at a truncated `SPI_CSQ_WF_ACT...` line, so file guards, includes, register address definitions, and later fields are unavailable here.
- Several fields are hardware-sensitive controls such as error injection, cache invalidation, fault handling, debug halt, memory protection overrides, and shader command controls. Incorrect writes could hang the GPU, corrupt execution state, or hide/report faults incorrectly.
- Some names appear duplicated by block family, such as `SQ_EDC_CNT`, `SQC_EDC_CNT`, and repeated UE/CE status layouts. Consumers must use the exact register prefix and not assume same semantics across blocks.
- Masks use `L`-suffixed constants and are generally 32-bit layouts; code should avoid sign-extension surprises when storing in signed long on unusual build targets, though Linux driver code typically uses fixed-width unsigned register values.

Study notes: read these definitions as a register map vocabulary. For any field, the pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; extraction is generally `(value & MASK) >> SHIFT`, and composition is `(field << SHIFT) & MASK`. The visible chunk is especially useful for studying AMD shader instruction encoding layouts, image/buffer descriptor bit packing, SQC/SQ EDC fault reporting, and SPI wave/debug accounting.
