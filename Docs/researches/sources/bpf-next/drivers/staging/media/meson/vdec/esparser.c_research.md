# Research: sources/bpf-next/drivers/staging/media/meson/vdec/esparser.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/esparser.c`
- Purpose: driver for the Amlogic elementary-stream parser that feeds VIFIFO, pads packets with start codes, rewrites VP9 headers into an Amlogic-specific format, queues EOS markers, and rate-limits source submission based on VIFIFO/capture-buffer availability.
- Important symbols/config: parser register definitions; `vp9_update_header()` inserts 16-byte `AMLV` headers per frame; `esparser_pad_start_code()` ensures 4 KiB minimum packets and appends `000001ff`; `esparser_write_data()` triggers parser fetch and waits for ISR completion; `esparser_queue_all_src()` is the session workqueue feeder.
- Dependencies/integration: uses `amvdec_read/write_parser()`, `amvdec_add_ts()/remove_ts()`, `v4l2_m2m` queue helpers, and codec hooks like `num_pending_bufs()` / `eos_sequence()`.
- Risks: `wq` and `search_done` are file-global, so completion state is not per-core/per-session. In VP9 queueing, `num_dst_bufs -= 3` is done on `u32` and can underflow if too few capture buffers are available. `vp9_update_header()` mutates the source buffer in place and fails if the plane is fully packed.
- Study notes: this file is the producer side of timestamp/offset correlation. Understanding `esparser_get_offset()` is important for later `amvdec_dst_buf_done_offset()` matching.
