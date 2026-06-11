## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.c`
- Purpose: defines static CABAC initialization data consumed by the Rockchip decoder backends for H.264 and HEVC.
- Important symbols: `CABAC_ENTRY()` expands one H.264 context row into four init sets; `rkvdec_h264_cabac_table[4][464][2]` stores `(m,n)` init pairs for the four H.264 CABAC init categories; `rkvdec_hevc_cabac_table[RKV_HEVC_CABAC_TABLE_SIZE]` is a flat byte table for HEVC.
- Dependencies: only includes [`rkvdec-cabac.h`] and relies on Linux integer types (`s8`, `u8`) from that header chain.
- Integration role: both H.264 and HEVC start paths copy these tables into coherent DMA “private tables” so hardware can read CABAC state seeds directly.
- Risks: this is effectively firmware-like data, so correctness is all-or-nothing; the undocumented H.264 ctxIdx 399..463 block and the opaque HEVC byte blob are hard to audit and easy to break if edited manually.
- Study notes: the H.264 comments map data back to H.264 spec section 9.3.1.1; most of the file is data, not logic, so the main thing to verify is consumers’ expected layout and size.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.h`
- Purpose: exports CABAC table declarations and the HEVC table size constant.
- Important symbols: `RKV_HEVC_CABAC_TABLE_SIZE` is `27456`; externs expose `rkvdec_h264_cabac_table` and `rkvdec_hevc_cabac_table`.
- Dependencies: includes `<linux/types.h>` for fixed-width integer types.
- Integration role: shared contract between the table-definition TU and codec backends that DMA-copy the tables into hardware-visible memory.
- Risks: the HEVC size macro is ABI-relevant for buffer layout; changing it without changing all consumers would corrupt later fields in private tables.
- Study notes: this header is intentionally minimal; it defines the memory contract, not the decode algorithm.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.c`
- Purpose: common H.264 helper code for reference lookup, hardware RPS/scaling-list assembly, format sizing, SPS validation, and per-run control extraction.
- Important symbols: `lookup_ref_buf_idx()` maps DPB timestamps to capture buffers via `vb2_find_buffer`; `assemble_hw_rps()` packs reflists into `struct rkvdec_rps`; `assemble_hw_scaling_list()` copies V4L2 scaling matrices when present; `rkvdec_h264_adjust_fmt()`, `rkvdec_h264_get_image_fmt()`, `rkvdec_h264_validate_sps()`, and `rkvdec_h264_run_preamble()` provide backend-independent policy.
- Dependencies: V4L2 stateless H.264 controls, mem2mem/vb2 infrastructure, and local structs from [`rkvdec.h`] / [`rkvdec-h264-common.h`].
- Integration role: [`rkvdec-h264.c`] uses these helpers to keep hardware programming code focused on register/packet layout instead of control interpretation.
- Risks: `set_dpb_info()` assumes `refnum` stays in 0..15 and silently drops anything outside the `switch`; `lookup_ref_buf_idx()` leaves missing refs as `NULL`, so later code must preserve the “invalid but handled” convention.
- Study notes: `assemble_hw_rps()` explicitly avoids programming frame number 0 for inactive entries because hardware misinterprets it as a valid ref; that comment captures a key hardware quirk.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.h`
- Purpose: defines H.264-specific runtime state and hardware-facing packed structs shared by H.264 helpers and backend code.
- Important symbols: `struct rkvdec_h264_scaling_list`, `struct rkvdec_h264_reflists`, `struct rkvdec_h264_run`, `struct rkvdec_rps_entry`, and `struct rkvdec_rps`.
- Dependencies: V4L2 H.264 types, mem2mem/vb2, and shared decoder context types from [`rkvdec.h`].
- Integration role: describes the exact DMA/private-table layout expected by H.264 helper code and register programming code.
- Risks: `__packed` bitfield structs are hardware-layout-sensitive and compiler-layout-sensitive; any field reorder or width change is effectively an ABI change with the decoder block.
- Study notes: `entries[12]` in `struct rkvdec_rps` matches 3 reflists × 4 groups of 8 refs packed by `set_dpb_info()`.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264.c`
- Purpose: H.264 backend that allocates private DMA tables, serializes SPS/PPS/scaling/RPS state into hardware format, programs registers, and starts decode.
- Important symbols/configuration: `RKV_CABAC_INIT_BUFFER_SIZE` and `RKV_ERROR_INFO_SIZE` size private-table regions; `struct rkvdec_h264_priv_tbl` is the hardware blob; `set_ps_field()` writes arbitrary bitfields into serialized PPS packets; `assemble_hw_pps()` translates V4L2 SPS/PPS/DPB state to the hardware packet; `config_registers()` sets stream/base/stride/ref/PPS/RPS/error buffers; `rkvdec_h264_start()/stop()/run()` implement backend lifecycle; `rkvdec_h264_fmt_ops` exposes the backend ops table.
- Dependencies: common H.264 helpers, CABAC tables, register definitions, V4L2 stateless H.264 controls, DMA-coherent allocation, and the generic `rkvdec` core hooks (`rkvdec_run_preamble/postamble`, watchdog, MMIO helpers).
- Integration role: this is the codec-specific execution engine behind the generic Rockchip decoder framework for H.264 streams.
- Risks: packet serialization is dense and hardware-specific, so offset mistakes are hard to detect; `assemble_hw_pps()` depends on userspace-provided `column_width_minus1`/`row_height_minus1`-style arrays already normalized elsewhere; reference fallback to the destination buffer hides missing refs but could make corruption look like decode success.
- Study notes: the backend copies `rkvdec_h264_cabac_table` into DMA memory at start, then points `cabactbl_base` at that copy; SPS width/height are written in macroblock units, deliberately allowing decode into a larger allocation.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.c`
- Purpose: common HEVC helpers for tile layout derivation, scaling-list translation/caching, short/long-term RPS construction, reference buffer lookup, format sizing, image-format selection, and per-run control extraction.
- Important symbols: `compute_tiles_uniform()` / `compute_tiles_non_uniform()` derive tile widths/heights; `translate_scaling_list()` builds the hardware’s custom scaling-factor layout; `rkvdec_hevc_assemble_hw_scaling_list()` caches converted matrices; `st_ref_pic_set_prediction()` and `st_ref_pic_set_calculate()` implement HEVC short-term RPS derivation rules; `rkvdec_hevc_assemble_hw_rps()` combines ST/LT RPS; `get_ref_buf()` resolves DPB entries to buffers with destination fallback.
- Dependencies: HEVC V4L2 controls, shared decoder/variant ops, vb2/mem2mem, and packed RPS/scaling structs from [`rkvdec-hevc-common.h`].
- Integration role: feeds [`rkvdec-hevc.c`] with hardware-ready scaling and RPS data while isolating most spec arithmetic from the backend register code.
- Risks: `rkvdec_hevc_prepare_hw_st_rps()` allocates `calculated_rps_st_sets` with `kzalloc()` but does not check for allocation failure before use; its `memcmp()`/`memcpy()` cache logic uses `sizeof(struct v4l2_ctrl_hevc_ext_sps_st_rps)`, which only covers one element even though the code processes an array of sets.
- Study notes: the scaling conversion depends on `variant->ops->flatten_matrices()`, so matrix byte order is variant-specific; the ST-RPS helpers closely mirror HEVC spec equations 7-59 through 7-71.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc-common.h`
- Purpose: declares HEVC runtime state, scaling and RPS hardware layouts, and the shared helper API.
- Important symbols: `struct rkvdec_rps_refs`, `struct rkvdec_rps_short_term_ref_set`, `struct rkvdec_rps`, `struct rkvdec_hevc_run`, and `struct scaling_factor`.
- Dependencies: mem2mem, Linux integer types, and [`rkvdec.h`].
- Integration role: defines the memory-format contract used by HEVC helpers and the backend’s private DMA table.
- Risks: heavy use of packed bitfields again makes layout compiler- and hardware-sensitive; `struct rkvdec_rps_short_term_ref_set` is especially dense and easy to mismatch with hardware expectations.
- Study notes: `struct scaling_factor` documents the hardware’s nontrivial layout: `scalingfactor0`, rotated/copied `scalingfactor1`, compact DC coefficients, then padding.

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc.c`
- Purpose: HEVC backend that allocates the private DMA table, serializes SPS/PPS and software-built RPS packets, programs references/strides/registers, and launches hardware decode.
- Important symbols/configuration: `RKV_SCALING_LIST_SIZE`, `RKV_PPS_SIZE`, `RKV_PPS_LEN`, `RKV_RPS_SIZE`, `RKV_RPS_LEN` size hardware packet regions; `struct rkvdec_hevc_priv_tbl` contains CABAC/scaling/PPS/RPS blobs; `assemble_hw_pps()` writes the serialized PPS/SPS packet; `assemble_sw_rps()` packs slice reflists and RPS bit offsets into the 8-word-per-slice hardware format; `config_registers()` sets stream/output/ref/PPS/RPS addresses and stride fields; `rkvdec_hevc_validate_sps()` enforces supported chroma/depth/dimensions; `rkvdec_hevc_fmt_ops` exposes the backend interface.
- Dependencies: HEVC common helpers, CABAC data, register definitions, DMA/vb2/V4L2 stateless HEVC controls, and generic `rkvdec` core services.
- Integration role: codec-specific execution backend for HEVC within the Rockchip decoder framework; it mirrors the H.264 backend but with HEVC-specific packet layouts and quirks.
- Risks: `assemble_sw_rps()` only serializes up to 15 DPB refs into register bases and assumes slice reflist indexing matches decode params; the RPS/PPS bitfield packing is highly opaque and hard to verify without hardware docs; `rkvdec_hevc_validate_sps()` only allows chroma formats `0` and `1`, which is stricter than the H.264 path and may reject some control combinations intentionally.
- Study notes: unlike H.264, HEVC’s start path does not pre-validate SPS via control lookup before allocation in `start()`; validation happens in `try_ctrl()`. Also, HEVC decode start optionally disables QoS via a visible variant quirk and toggles `RKVDEC_WR_DDR_ALIGN_EN` based on tile usage.
