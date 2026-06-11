# Research: sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.c

Source group: `group-002237-7fcc3db1073b`
Grouped report: `Docs/researches/groups/group-002237-7fcc3db1073b_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/vivid-kthread-touch.c`
Dedicated touch-capture scheduler patterned after the video capture thread: it drains `touch_cap_active`, applies request state, calls `vivid_fillbuff_tch()`, timestamps/completes the buffer, and paces streaming from `timeperframe_tch_cap`. Its dependencies are narrow (`vivid-touch-cap`, VB2, control requests, device mutex/spinlock), but the visible copy/paste risks are notable: `dropped_bufs` is unused, the resync branch clears `dev->cap_seq_resync` instead of `touch_cap_seq_resync`, the long-jiffies reset updates `cap_seq_offset` instead of `touch_cap_seq_offset`, and timestamp assignment also happens after `vb2_buffer_done()`.
