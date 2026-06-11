# Research: sources/bpf-next/drivers/tty/n_tty.c

Source group: `group-003375-e9bd835b757b`
Grouped report: `Docs/researches/groups/group-003375-e9bd835b757b_research.md`

## `sources/bpf-next/drivers/tty/n_tty.c`
Implements the default `N_TTY` line discipline: canonical/noncanonical input editing, signal generation, echoing, software flow control, poll/read/write behavior, and output post-processing. This is the main tty text discipline, not a transport-specific driver.

Important symbols and configuration:
- `struct n_tty_data` is the full state machine: circular read/echo buffers, producer/consumer indices, canonical markers, per-byte flags, echo bookkeeping, column tracking, and read/output locks.
- Input processing is split by mode: `n_tty_receive_buf_real_raw()`, `_raw()`, `_standard()`, `_closing()`, with top-level routing in `n_tty_receive_buf_common()`.
- Canonical editing logic lives in `eraser()`, `n_tty_receive_char_canon()`, newline/EOF handling, and the `read_flags` bitmap.
- Echo is its own subsystem: `add_echo_byte()`, `echo_*()` helpers, `commit_echoes()`, `process_echoes()`, `flush_echoes()`.
- `n_tty_set_termios()` rebuilds mode-dependent behavior, especially `char_map`, `raw`, and `real_raw`.

Dependencies and integration role:
- Registered as the default `N_TTY` ldisc and exported via `n_tty_inherit_ops()` so other ldiscs can reuse its methods.
- Relies on tty core semaphores/waitqueues, `tty_buffer_*` worker interactions, packet mode support for ptys, `tty_audit`, fasync, and termios macros.
- `receive_buf2` and `lookahead_buf` integrate with newer tty buffering/flow-control hooks.

Risks and study notes:
- Concurrency is subtle: producer/consumer coordination uses `termios_rwsem`, `atomic_read_lock`, `output_lock`, and release/acquire barriers around `read_tail`, `commit_head`, and echo buffer publication.
- Buffer semantics differ sharply between canonical and noncanonical mode; line length truncation and overflow behavior are deliberate, especially near the 4096-byte buffer limit.
- Echo processing is stateful and can discard old echo data under pressure (`ECHO_DISCARD_WATERMARK`), which is intentional but easy to misread.
- Best study path: `n_tty_set_termios()` to understand mode selection, then `n_tty_receive_buf_common()`, then `n_tty_read()` / `n_tty_write()`.
