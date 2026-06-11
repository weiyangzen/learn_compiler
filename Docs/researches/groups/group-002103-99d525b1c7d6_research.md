## `sources/bpf-next/drivers/media/common/v4l2-tpg/v4l2-tpg-colors.c`
- Purpose: defines the V4L2 test-pattern generator’s canonical RGB palette (`tpg_colors`) plus precomputed lookup tables for transfer-function conversion and color-space conversion (`tpg_rec709_to_linear`, `tpg_linear_to_rec709`, `tpg_csc_colors`). The runtime path is table-driven; the `COMPILE_APP` path is an offline generator for regenerating those tables.
- Important symbols/config: `tpg_colors[TPG_COLOR_MAX]` holds base 8-bit sRGB colors, with the first 8 entries specially chosen for CSC testing; generated tables use 12-bit-ish fixed-point values in `0x000..0xff0` to preserve precision. `tpg_csc_colors[V4L2_COLORSPACE_*][V4L2_XFER_FUNC_*][...]` is keyed by kernel enum values, so array dimensions and sparse designated initializers are ABI-sensitive to `videodev2.h`.
- Dependencies: runtime side includes `<linux/videodev2.h>` and `<media/tpg/v4l2-tpg.h>` for enum/layout compatibility. Generator side depends on `libm`, `pow()`, and local conversion matrices/transfer functions such as `rec709_to_bt2020`, `transfer_rgb_to_smpte2084`, and `csc()`.
- Integration role: `v4l2-tpg-core.c` consumes `tpg_colors`, `tpg_rec709_to_linear`, `tpg_linear_to_rec709`, and `tpg_csc_colors` during per-pattern color precalculation, especially for CSC color bars and BT.2020 constant-luminance handling.
- Risks: manual edits to generated tables are fragile; enum growth/reordering in V4L2 headers can silently invalidate sparse table coverage; `csc()` clamps post-matrix RGB into `[0,1]`, so out-of-gamut behavior is intentionally flattened; generator and checked-in tables can drift if not regenerated together.
- Study notes: the interesting logic is in the `COMPILE_APP` section, not the giant static tables. Focus on the matrix set, transfer functions, and the exact generation loop in `main()` to understand what runtime assumptions the fixed tables encode.

## `sources/bpf-next/drivers/media/common/v4l2-tpg/v4l2-tpg-core.c`
- Purpose: core implementation of the V4L2 test-pattern generator. It initializes state, classifies pixel formats, precalculates colors and pattern lines, converts among RGB/Y'CbCr/HSV/Luma encodings, renders two-pixel units into many packed/planar formats, overlays text, and fills output buffers with optional broadcast extras.
- Important symbols/config: exported string tables (`tpg_pattern_strings`, `tpg_aspect_strings`), global `font8x16`, memory lifecycle (`tpg_init`, `tpg_alloc`, `tpg_free`), format setup (`tpg_s_fourcc`), color pipeline (`precalculate_color`, `color_to_ycbcr`, `ycbcr_to_color`, `color_to_hsv`), line cache generation (`tpg_precalculate_line`), text rendering (`tpg_gen_text`), and final buffer emission (`tpg_fill_plane_buffer`, `tpg_fillbuffer`). The `recalc_*` flags gate expensive recomputation.
- Dependencies: relies on `v4l2-tpg.h` for `struct tpg_data`, helper macros like `tpg_hdiv()/tpg_hscale_div()`, and color tables from `v4l2-tpg-colors.c`. It also depends heavily on V4L2 enums/macros (`V4L2_PIX_FMT_*`, `V4L2_FIELD_*`, `V4L2_MAP_*_DEFAULT`) and kernel helpers (`vzalloc`, `vfree`, `get_random_u8`, `clamp`, `WARN_ON_ONCE`).
- Integration role: this is the runtime engine used by media drivers/tests that want synthetic frames across many pixel formats and broadcast-style modes. It bridges abstract pattern/color controls to actual plane bytes, including Bayer layouts, subsampled YUV, RGB packings, field sequencing, and optional SAV/EAV/guard-band insertion.
- Risks: `tpg_s_fourcc()` is a large format switch and must stay consistent across `color_enc`, plane counts, downsampling, masks, and `twopixelsize`; mistakes there corrupt all later rendering. Color conversion paths mix multiple ranges/encodings and assume internal Rec.709-derived full-range RGB, so quantization/range edge cases are easy to break. `gen_twopix()` is especially bug-prone because each format packs channels differently, including endian-sensitive and Bayer-specialized cases.
- Study notes: follow the pipeline in this order: `tpg_s_fourcc()` -> `tpg_recalc()` -> `tpg_precalculate_colors()` -> `tpg_precalculate_line()` -> `tpg_fill_plane_buffer()`. The CSC pattern path is special: it pulls precomputed converted RGB triplets from `tpg_csc_colors` rather than raw `tpg_colors`.

## `sources/bpf-next/drivers/media/common/videobuf2/Kconfig`
- Purpose: declares Kconfig symbols for the videobuf2 subsystem pieces used by media drivers.
- Important symbols/config: `VIDEOBUF2_CORE`, `VIDEOBUF2_V4L2`, `VIDEOBUF2_MEMOPS`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `VIDEOBUF2_DMA_SG`, and `VIDEOBUF2_DVB`, all `tristate`. Several options `select` lower-level dependencies such as `DMA_SHARED_BUFFER`, `VIDEOBUF2_CORE`, and `VIDEOBUF2_MEMOPS`.
- Dependencies: this file expresses build-time dependency wiring only; implementation lives in sibling `.c` files and the Makefile.
- Integration role: determines which videobuf2 backends and wrappers can be built as built-ins or modules, and ensures required common layers are pulled in automatically.
- Risks: `select` forces dependencies and can hide invalid config combinations if higher-level requirements are broader than what this file encodes. `VIDEOBUF2_V4L2` notably does not `select VIDEOBUF2_CORE` here, so users of the symbol depend on other Kconfig wiring elsewhere.
- Study notes: read together with the Makefile; Kconfig controls symbol visibility and dependency propagation, while the Makefile maps symbols to concrete objects.

## `sources/bpf-next/drivers/media/common/videobuf2/Makefile`
- Purpose: maps videobuf2 Kconfig symbols to compiled objects and assembles the common core aggregate object.
- Important symbols/config: `videobuf2-common-objs := videobuf2-core.o frame_vector.o` plus conditional `vb2-trace.o` when `CONFIG_TRACEPOINTS=y`. Final outputs are `videobuf2-common.o`, `videobuf2-dma-contig.o`, `videobuf2-dma-sg.o`, `videobuf2-dvb.o`, `videobuf2-memops.o`, `videobuf2-v4l2.o`, and `videobuf2-vmalloc.o`.
- Dependencies: tied directly to the Kconfig symbols in the sibling `Kconfig`; `vb2-trace.o` is a build-time optional component guarded by tracepoint support.
- Integration role: defines the actual link composition of the videobuf2 subsystem in this subtree, especially that `frame_vector.o` is part of the core aggregate rather than a standalone module.
- Risks: comment explicitly requires alphabetical order by Kconfig name, so edits must preserve that convention. Adding a new source file to the subsystem may require touching both the aggregate `*-objs` list and an `obj-$(CONFIG_...)` line.
- Study notes: the split between aggregate object composition and symbol-to-object mapping is standard kernel build style; `frame_vector.c` is always part of `VIDEOBUF2_CORE`.

## `sources/bpf-next/drivers/media/common/videobuf2/frame_vector.c`
- Purpose: utility for pinning user virtual address ranges and carrying the resulting backing frames as either `struct page *` pointers or PFNs inside `struct frame_vector`.
- Important symbols/config: `get_vaddr_frames()` pins with `pin_user_pages_fast(..., FOLL_LONGTERM | [FOLL_WRITE])`; `put_vaddr_frames()` unpins via `unpin_user_pages()`. `frame_vector_to_pages()` and `frame_vector_to_pfns()` convert in-place between representations. `frame_vector_create()` allocates with `kvmalloc(struct_size(...))`; `frame_vector_destroy()` asserts no outstanding frames.
- Dependencies: uses MM/pinning APIs from `<linux/mm.h>` and related headers, plus `struct frame_vector` helpers from `<media/frame_vector.h>` such as `frame_vector_pages()` and `frame_vector_pfns()`.
- Integration role: provides common videobuf2 infrastructure for importing user-backed memory safely enough for long-term media buffer use, while allowing downstream code to work with either pages or PFNs.
- Risks: long-term page pinning (`FOLL_LONGTERM`) has system-wide MM implications and must be paired with `put_vaddr_frames()`. Conversion APIs do not acquire new page refs; callers must respect whether refs were actually taken (`got_ref`). The file comment mentions it no longer follows `VM_IO` mappings, so users expecting arbitrary PFN-mapped VMAs may get failures.
- Study notes: the representation is intentionally mutable but not type-safe; `vec->ptrs` is reinterpreted as either `struct page **` or `unsigned long *`. Track `is_pfns`, `got_ref`, and `nr_frames` carefully when reading callers.

## `sources/bpf-next/drivers/media/common/videobuf2/vb2-trace.c`
- Purpose: tracepoint definition/exports unit for videobuf2.
- Important symbols/config: `#define CREATE_TRACE_POINTS` before including `<trace/events/vb2.h>` causes the tracepoint definitions to be emitted here; exported tracepoints are `vb2_buf_done`, `vb2_buf_queue`, `vb2_dqbuf`, and `vb2_qbuf`.
- Dependencies: build is conditional from the Makefile on `CONFIG_TRACEPOINTS`; semantic definitions live in `trace/events/vb2.h`.
- Integration role: centralizes vb2 tracepoint instantiation so other objects can reference the trace events without multiple-definition issues, and exports them to GPL modules.
- Risks: this file is tiny but sensitive to include discipline; moving `CREATE_TRACE_POINTS` or duplicating it elsewhere would break tracepoint linkage.
- Study notes: treat this as glue code. The meaningful trace schema is not visible here; this file only activates and exports it.
