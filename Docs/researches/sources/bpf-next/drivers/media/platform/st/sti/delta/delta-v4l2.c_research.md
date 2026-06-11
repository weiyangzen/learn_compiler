# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-v4l2.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-v4l2.c`
- Purpose: main DELTA V4L2 mem2mem decoder driver and instance scheduler.
- Important symbols: decoder registry `delta_decoders[]`, format negotiation helpers, EOS handling (`delta_decoder_stop_cmd()` / `delta_complete_eos()`), workqueue decode path `delta_run_work()`, vb2 ops for AUs and output frames, device probe/remove/PM.
- Dependencies: V4L2 M2M, VB2 DMA-contig, runtime PM, clocks, DELTA core types, IPC init/exit, and codec backends via `struct delta_dec`.
- Integration role: central orchestrator for stream setup, decoder selection, AU/frame queueing, timestamp FIFO management, frame recycling, and module registration as `/dev/video*`.
- Risks: startup sequence depends on the first OUTPUT buffer containing enough stream header data; timestamps are assigned FIFO-style and can drift if codec discards/holds frames in unexpected ways; EOS completion may be delayed until a free capture buffer reappears.
- Study notes: the state machine is small but important: `WF_FORMAT` → `WF_STREAMINFO` → `READY` → `WF_EOS`/`EOS`. Most subtle behavior follows from that progression.
