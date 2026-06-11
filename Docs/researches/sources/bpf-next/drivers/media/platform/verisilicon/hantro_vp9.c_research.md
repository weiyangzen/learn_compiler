# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp9.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp9.c`
- Purpose: VP9 decoder setup code for hardware-side auxiliary memory sizing and V4L2-facing count-table pointer wiring.
- Important symbols: `hantro_vp9_tile_filter_size()`, `hantro_vp9_bsd_control_size()`, `hantro_vp9_segment_map_size()`, `hantro_vp9_prob_tab_size()`, `hantro_vp9_count_tab_size()`, `hantro_vp9_tile_info_size()`, `init_v4l2_vp9_count_tbl()`, `hantro_vp9_dec_init()`, `hantro_vp9_dec_exit()`.
- Configuration/state: uses maximum supported VP9 dimensions from the variant’s `dec_fmts` entry to size persistent DMA buffers: `tile_edge`, double-buffered `segment_map`, and `misc`. `misc` contains packed probability state, symbol counts, and tile info with recorded offsets.
- Dependencies: `hantro.h`, `hantro_hw.h`, local VP9 structs from `hantro_vp9.h`, DMA coherent APIs, V4L2 mem2mem headers.
- Integration role: codec init/exit backend for VP9 decode variants. `init_v4l2_vp9_count_tbl()` builds pointer aliases from the hardware count buffer into the V4L2/stateless VP9 library view stored in `ctx->vp9_dec.cnts`.
- Risks: size/offset math is hardware ABI-critical; the `INNER_LOOP` macro hides dense pointer setup logic; init scans `variant->dec_fmts` for `V4L2_PIX_FMT_VP9_FRAME`, so format tables must stay synchronized with codec-op exposure.
- Study notes: understand this file together with `hantro_vp9.h`; the header defines the binary layouts that these buffer sizes and pointer maps assume.
