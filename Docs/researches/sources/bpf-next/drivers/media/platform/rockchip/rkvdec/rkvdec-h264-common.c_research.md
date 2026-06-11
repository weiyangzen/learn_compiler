# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.c

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-h264-common.c`
- Purpose: common H.264 helper code for reference lookup, hardware RPS/scaling-list assembly, format sizing, SPS validation, and per-run control extraction.
- Important symbols: `lookup_ref_buf_idx()` maps DPB timestamps to capture buffers via `vb2_find_buffer`; `assemble_hw_rps()` packs reflists into `struct rkvdec_rps`; `assemble_hw_scaling_list()` copies V4L2 scaling matrices when present; `rkvdec_h264_adjust_fmt()`, `rkvdec_h264_get_image_fmt()`, `rkvdec_h264_validate_sps()`, and `rkvdec_h264_run_preamble()` provide backend-independent policy.
- Dependencies: V4L2 stateless H.264 controls, mem2mem/vb2 infrastructure, and local structs from [`rkvdec.h`] / [`rkvdec-h264-common.h`].
- Integration role: [`rkvdec-h264.c`] uses these helpers to keep hardware programming code focused on register/packet layout instead of control interpretation.
- Risks: `set_dpb_info()` assumes `refnum` stays in 0..15 and silently drops anything outside the `switch`; `lookup_ref_buf_idx()` leaves missing refs as `NULL`, so later code must preserve the “invalid but handled” convention.
- Study notes: `assemble_hw_rps()` explicitly avoids programming frame number 0 for inactive entries because hardware misinterprets it as a valid ref; that comment captures a key hardware quirk.
