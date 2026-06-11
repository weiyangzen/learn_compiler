# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.h`
- Purpose: public interface and protocol usage contract for DELTA firmware IPC.
- Important symbols: APIs `delta_ipc_init/exit/open/set_stream/decode/close` plus detailed comments describing parameter residency requirements.
- Dependencies: depends on DELTA context/buffer/param types.
- Integration role: codec implementations, notably MJPEG, include this header to talk to firmware without knowing RPMsg details.
- Risks: contract is strict about param/status memory being inside the shared IPC buffer; misuse will fail validation in `delta-ipc.c`.
- Study notes: comments here are more informative than the implementation for understanding intended buffer ownership.
