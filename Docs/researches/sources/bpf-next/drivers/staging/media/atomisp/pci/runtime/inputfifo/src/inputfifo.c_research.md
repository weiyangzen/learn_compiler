# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/inputfifo/src/inputfifo.c

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/inputfifo/src/inputfifo.c`
- Implements streaming-to-MIPI token emission through the event FIFO, including SOF/SOL/EOL/EOF markers, channel/format tagging, and special handling for YUV420, legacy YUV420, and RGB in 2ppc mode.
- Key pieces: per-channel `inputfifo_instance` state, global `inputfifo_curr_ch_id/inputfifo_curr_fmt_type`, token send helpers, `inputfifo_send_line2`, `inputfifo_send_frame`, and format classification via `inputfifo_determine_type`.
- Risks/study notes: the path busy-waits on `can_event_send_token`, uses mutable globals for current channel/format, and has no locking or strong streaming-state validation. Correctness depends on caller-supplied data already matching CSS receiver expectations.
