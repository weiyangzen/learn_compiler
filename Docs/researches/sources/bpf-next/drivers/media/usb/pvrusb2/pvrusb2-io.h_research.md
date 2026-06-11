# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-io.h

Source group: `group-002266-1bebcb75a311`
Grouped report: `Docs/researches/groups/group-002266-1bebcb75a311_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-io.h`
- Purpose: public interface for the stream/buffer transport layer.
- Important symbols/configuration: `enum pvr2_buffer_state`, `struct pvr2_stream_stats`, lifecycle APIs for stream creation/setup, buffer count control, buffer accessors, queueing, and stats.
- Dependencies: USB and list headers; opaque `pvr2_stream`/`pvr2_buffer` types.
- Integration role: used by hardware code and read-path code without exposing internal list/URB details.
- Risks: callers must respect buffer state expectations; the API is intentionally low-level and does not enforce sequencing itself.
- Study notes: pair this header with `pvrusb2-io.c` to see the ownership rules for buffers.
