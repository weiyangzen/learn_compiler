# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp8.c

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp8.c`
- Purpose: VP8 decoder support code for probability-table packing and auxiliary DMA buffer allocation.
- Important symbols: `struct vp8_prob_tbl_packed`, `hantro_vp8_dec_mc_filter`, `hantro_vp8_prob_update()`, `hantro_vp8_dec_init()`, `hantro_vp8_dec_exit()`.
- Configuration/state: `hantro_vp8_prob_update()` serializes `v4l2_ctrl_vp8_frame` entropy fields into the hardware layout stored in `ctx->vp8_dec.prob_tbl.cpu`. Init computes segment-map size from macroblock dimensions and allocates coherent DMA buffers for `segment_map` and `prob_tbl`.
- Dependencies: `hantro.h`, V4L2 VP8 control structs/constants, DMA coherent allocation APIs.
- Integration role: plugged into variant `codec_ops` as the VP8 decoder’s `init/exit`; the packed tables are presumably consumed by hardware run code elsewhere.
- Risks: table packing is layout-sensitive and uses raw byte offsets, so any mismatch with hardware expectations is high impact; cleanup only frees what this file allocates, so partial-init correctness matters.
- Study notes: the packed layout and explicit “header/footer” coefficient copies are the main ABI-relevant part here.
