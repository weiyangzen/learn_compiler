# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu-dec.c

Source group: `group-002184-25787b159447`
Grouped report: `Docs/researches/groups/group-002184-25787b159447_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu-dec.c`
- Purpose: V4L2 mem2mem decoder frontend for Wave5, covering format negotiation, queueing, ring-buffer feeding, sequence init, framebuffer preparation, drain/EOS/DRC handling, job scheduling, file ops, and video-device registration.
- Important symbols: format tables `dec_fmt_list`, state machine helpers `switch_state`/`set_instance_state`, streaming helpers `wave5_vpu_dec_start/stop`, core scheduler hooks `wave5_vpu_dec_device_run`, `wave5_vpu_dec_job_ready`, `wave5_vpu_dec_finish_decode`, ring-buffer helpers `fill_ringbuffer`/`write_to_ringbuffer`, and device open/register routines.
- Dependencies: V4L2 M2M/VB2/runtime PM, shared helper layer, and many Wave5 hardware API wrappers not shown here (`wave5_vpu_dec_open`, `wave5_vpu_dec_issue_seq_init`, `wave5_vpu_dec_start_one_frame`, etc.).
- Integration role: this is the user-visible decoder node. It translates V4L2 IOCTL/queue actions into Wave5 firmware operations and manages both compressed ring-buffer input and linear/FBC capture surfaces.
- Risks: concurrency is complex: `state_spinlock`, `feed_lock`, runtime PM, IRQ completion, and M2M job state all interact. `fill_ringbuffer()` copies from `vb2_plane_vaddr()` even though OUTPUT queue allows `DMABUF`; imported buffers without a kernel mapping can fail feeding. `stop_streaming()` polls queue status in a tight loop with no visible timeout, so a wedged firmware path could spin.
- Study notes: the decode flow is staged: OUTPUT stream-on allocates/open ring buffer and instance; first jobs perform sequence init; CAPTURE buffers are then turned into both compressed internal FBC buffers and user-visible linear display buffers; steady-state decode alternates between feeding the ring and issuing `DEC_PIC`; EOS and dynamic resolution change are both surfaced through V4L2 events.
