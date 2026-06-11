# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-cap.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-meta-cap.c`
Implements webcam-only metadata capture using `V4L2_META_FMT_UVC`: VB2 queue setup/prepare/queue/start/stop hooks, format enumeration/get ioctls, and `vivid_meta_cap_fillbuff()`. Streaming is delegated to the shared capture thread, which treats metadata capture like another queue alongside video/VBI; the payload struct is fixed-size and filled with timestamps, SOF, flags, and optional PTS/SCR fields. Dependencies are VB2, V4L2 meta format ABI, Linux UVC metadata flags, and `vivid-kthread-cap`. Visible risk: `vivid_meta_cap_fillbuff()` writes multi-byte PTS/SCR values via `meta->buf[0]` / `meta->buf[buf_off]` byte lvalues while debug code reads them back as `__u32 *`, which strongly suggests truncation/packing ambiguity.
