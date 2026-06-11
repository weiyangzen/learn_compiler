## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU GC 9.0 register bitfield header. It contains C preprocessor `#define`s for register field shifts and masks, mostly using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is data-only: no functions, structs, includes, or executable logic.

Important symbol groups visible here:

- `SQC_*`: shader queue cache / scalar queue cache fields for DSM controls, EDC/FUE error counters, indirect SQ access, instruction encodings, thread trace token words, buffer/image/sampler resource descriptors, scratch/M0 index words, and UTCL1 instruction/data cache controls/status.
- `SQ_*`: shader core instruction encoding masks for `DS`, `EXP`, `FLAT`, `GLBL`, `MIMG`, `MTBUF`, `MUBUF`, `SMEM`, `SOP*`, `VOP*`, DPP, SDWA, EDC, thread trace, resource descriptor, and scratch formats.
- `SX_*`: `gc_shsdec` block debug/busy and blend/export-related masks.
- `SPI_*`: shader processor interpolator / wavefront lifetime / load-balancer / CU enable / debug / trap screen register fields.
- `TD_*` and `TA_*`: `gc_tpdec` texture data/addressing control, status, DSM/error injection, scratch, and filtering/determinism configuration fields.
- `GDS_*`: `gc_gdsdec` global data share config, busy/status, protection fault, VM protection fault, and EDC counter fields.

Dependencies are implicit C preprocessor usage by AMDGPU register programming code. Consumers are expected to combine these masks and shifts with register read/modify/write helpers from elsewhere. This file does not define register addresses in the visible chunk, only bit positions and masks.

Integration role: this header is ABI/binary-tooling relevant because it documents exact hardware bit layouts for GC 9.0 registers and instruction/resource descriptor encodings. Driver code, debug tools, trace decoders, error handling, and low-level register programming can use these constants to pack fields into 32-bit words or extract fields from hardware status values.

Risks and gotchas:

- The chunk starts mid-symbol (`_SHIFT 0xe`) and ends mid-definition (`#define GDS_EDC`), so this is not a complete view of the file.
- Masks must match shifts exactly; mistakes here would silently corrupt hardware register programming or decode wrong status bits.
- Many fields are adjacent packed 1- to 4-bit counters or selectors, so callers must clear with `_MASK` before setting shifted values.
- Several register families have near-duplicate layouts, such as `SQC_ICACHE_UTCL1_*` vs `SQC_DCACHE_UTCL1_*`, `SQC_DSM_CNTL2A` vs `2B`, and repeated `SPI_WF_LIFETIME_*` registers. Copy/paste edits are high risk.
- Some masks use 16-bit-looking constants such as `0xFFFFL` while most are 32-bit; callers should still treat register values as fixed-width hardware words.

Study notes: read this as a hardware register map, not hand-authored control flow. The most useful mental model is: comments name registers or address blocks, `_SHIFT` gives the starting bit, and `_MASK` gives the occupied bits. For compiler or binary-tooling study, the `SQ_*` instruction encoding groups and `SQ_*_RSRC_WORD*` descriptor layouts are the most relevant visible sections.
