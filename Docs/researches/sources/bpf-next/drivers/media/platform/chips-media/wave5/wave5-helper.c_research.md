# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-helper.c

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-helper.c`
- Purpose: shared utility layer for Wave5 instance teardown, VB2 queue setup, event subscription, format lookup, and buffer return helpers.
- Important symbols: `state_to_str`, `wave5_kfifo_alloc`, `wave5_cleanup_instance`, `wave5_vpu_release_device`, `wave5_vpu_queue_init`, `wave5_vpu_subscribe_event`, `wave5_find_vpu_fmt*`, `wave5_to_vpu_std`, `wave5_return_bufs`, `wave5_update_pix_fmt`.
- Dependencies: V4L2 M2M/VB2/control/event APIs and core Wave5 types from `wave5-helper.h`/`wave5-vpu.h`.
- Integration role: centralizes common decoder/encoder mechanics so frontend files mainly provide format tables and state-specific behavior.
- Risks: `wave5_vpu_queue_init()` assigns `sizeof(struct vpu_src_buffer)` to both source and destination queues; if capture buffers use a different private wrapper elsewhere, this is a sharp ABI assumption. `wave5_vpu_release_device()` mixes mutex and spinlock to protect the instance list; correctness depends on all IRQ and thread paths following the same split-lock discipline.
- Study notes: `wave5_update_pix_fmt()` is the main format normalizer: codec queues get one plane and a heuristic minimum bitstream size, raw queues are delegated to `v4l2_fill_pixfmt_mp()`.
