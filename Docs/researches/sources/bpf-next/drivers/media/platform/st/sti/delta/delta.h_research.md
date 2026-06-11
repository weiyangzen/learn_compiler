# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta.h`
- Purpose: shared internal contract for the DELTA decoder framework.
- Important symbols: instance states `enum delta_state`, data carriers `delta_streaminfo`, `delta_frameinfo`, `delta_au`, `delta_frame`, pluggable decoder interface `struct delta_dec`, device/context structs `delta_dev` and `delta_ctx`, and frame-state flags.
- Dependencies: V4L2 M2M, RPMsg, and config constants from `delta-cfg.h`.
- Integration role: defines the generic decode framework that codec backends plug into. `delta-v4l2.c` uses the callbacks; codec code fills them.
- Risks: buffer lifecycle is state-flag driven rather than refcounted, so misuse of `DELTA_FRAME_*` transitions can wedge reuse; `instance_id` is `u8`, so debug names wrap.
- Study notes: `struct delta_dec` is the key abstraction. Reading its callback comments gives the intended handshake better than any single implementation file.
