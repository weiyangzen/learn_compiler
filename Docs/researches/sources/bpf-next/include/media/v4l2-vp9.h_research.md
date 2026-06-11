# Research: sources/bpf-next/include/media/v4l2-vp9.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/v4l2-vp9.h`
- Purpose: helper declarations and state containers for VP9 probability/context management in stateless V4L2 decode pipelines.
- Important symbols: `struct v4l2_vp9_frame_context`, nested `struct v4l2_vp9_frame_mv_context`, `struct v4l2_vp9_frame_symbol_counts`, default tables (`v4l2_vp9_kf_*`, `v4l2_vp9_default_probs`), and adaptation/reset helpers such as `v4l2_vp9_fw_update_probs()` and `v4l2_vp9_adapt_*()`.
- Dependencies: relies on `media/v4l2-ctrls.h`, especially `v4l2_ctrl_vp9_compressed_hdr` and `v4l2_ctrl_vp9_frame`; this is tightly coupled to V4L2 stateless codec controls rather than generic codec code.
- Integration role: gives drivers/common code a canonical in-kernel layout for VP9 frame contexts and count buffers, avoiding ad hoc table definitions when programming hardware decoders or performing software-side probability updates.
- Risks: the multi-dimensional arrays are large and spec-shaped; indexing mistakes or mismatched count memory layouts are easy. `struct v4l2_vp9_frame_symbol_counts` uses pointers explicitly because hardware count memory ordering varies.
- Study notes: separate “forward update” from compressed-header deltas versus “backward adaptation” from decoded counts; that split mirrors VP9 spec behavior and is the main conceptual structure here.
