# Research: sources/bpf-next/drivers/tty/n_hdlc.c

Source group: `group-003375-e9bd835b757b`
Grouped report: `Docs/researches/groups/group-003375-e9bd835b757b_research.md`

## `sources/bpf-next/drivers/tty/n_hdlc.c`
Implements `N_HDLC`, a frame-oriented tty line discipline for synchronous HDLC-style drivers. Its contract is strict: each write is one frame, each receive callback is one full frame, and each read returns one frame or part of one frame tracked by a cookie.

Important symbols and configuration:
- `struct n_hdlc` owns four buffer lists: pending/free tx and rx queues, plus deferred tx work state (`write_work`, `tty_for_write_work`) and a small tx reentrancy gate (`tbusy`, `woke_up`).
- `struct n_hdlc_buf` is a flex-array frame buffer; `struct n_hdlc_buf_list` wraps a list with a count and spinlock.
- Module parameter `maxframe` controls buffer allocation and read/write truncation bounds; clamped at init to `[4096, 65535]`.
- Buffer management is centralized in `n_hdlc_buf_get/put/return()` and `n_hdlc_alloc_buf()`.

Dependencies and integration role:
- Integrates only as a tty line discipline (`n_hdlc_ldisc`); there is no separate tty driver or protocol parser here.
- Assumes the low-level tty driver bypasses flip-buffer fragmentation and calls `receive_buf` per complete frame.
- Uses workqueues to defer transmit wakeup handling (`n_hdlc_tty_write_work()`), and standard tty waitqueues for blocking read/write behavior.

Risks and study notes:
- Receive buffering can drop frames under memory pressure once free buffers are exhausted and `MAX_RX_BUF_COUNT` is reached.
- Writes larger than `maxframe` are silently truncated rather than rejected.
- The tx path assumes the driver either accepts a whole frame or returns short/busy; partial acceptance is treated as “frame pending” and the whole frame is re-queued.
- Good entry points for study are `n_hdlc_tty_receive()`, `n_hdlc_tty_read()`, and `n_hdlc_send_frames()`.
