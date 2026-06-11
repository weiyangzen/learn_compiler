# Research: sources/bpf-next/io_uring/kbuf.h

Source group: `group-003894-71392226393d`
Grouped report: `Docs/researches/groups/group-003894-71392226393d_research.md`

## `sources/bpf-next/io_uring/kbuf.h`
Declares kernel buffer-list structures and inline recycling/commit helpers used by recv/send and other buffer-select-capable operations. Key symbols are `struct io_buffer_list`, `struct io_buffer`, `struct buf_sel_arg`, feature flags (`IOBL_BUF_RING`, `IOBL_INC`, `KBUF_MODE_*`), and inline helpers like `io_do_buffer_select`, `io_kbuf_recycle`, `io_put_kbuf`, and `io_put_kbufs`. Dependencies are minimal but important: it relies on `linux/io_uring_types.h` request flags and UAPI buffer-ring layouts. Integration role is defining the shared contract between core completion code and opcode implementations about how selected buffers are consumed, recycled, and reported in CQE flags. Risks are mostly API/semantic: callers must distinguish legacy-selected buffers from ring-selected buffers and honor `REQ_F_BL_NO_RECYCLE`/`REQ_F_BUFFERS_COMMIT`. Study notes: read this header before `kbuf.c` and `net.c`; it explains the request-flag state machine compactly.
