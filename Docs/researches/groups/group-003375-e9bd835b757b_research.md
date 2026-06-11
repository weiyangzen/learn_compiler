## `sources/bpf-next/drivers/tty/n_gsm.c`
Implements the `N_GSM0710` line discipline plus a companion virtual tty driver (`gsmtty*`) for 3GPP 07.10/GSM 07.10 multiplexing over one underlying tty. It multiplexes many DLCIs over one serial link, supports both basic and advanced framing, exposes per-channel tty endpoints, and can repurpose a DLCI as an IP-style `net_device`.

Important symbols and configuration:
- `struct gsm_mux` is the core per-line-discipline state: framing parser, tx queues, timers (`kick_timer`, `t2_timer`, `ka_timer`), pending control command, global config (`t1/t2/t3/n2/k`, `mru/mtu`, `encoding`, `adaption`, `wait_config`, `keep_alive`).
- `struct gsm_dlci` models each logical channel: state machine (`DLCI_*`), tty port, fifo/skb transmit paths, modem signal state, per-channel config (`prio`, `ftype`, `k`, `adaption`, `mtu`), optional network interface.
- Encodings are split between `gsm0_receive()` / `gsm1_receive()` and `gsm_stuff_frame()`, with FCS helpers `gsm_fcs_add*()`.
- Userspace configuration enters through `gsmld_ioctl()` and `gsmtty_ioctl()` using `struct gsm_config`, `gsm_config_ext`, `gsm_dlci_config`, `gsm_netconfig` from `<linux/gsmmux.h>`.

Dependencies and integration role:
- Deeply tied to tty core: line discipline callbacks, `tty_port`, `tty_driver`, `tty_flip`, waitqueues, tty modem semantics.
- Uses workqueues for deferred transmit (`tx_work`), timers for retransmit/open/keepalive, `kfifo` for stream DLCIs, `sk_buff` for framed/network DLCIs, and `net_device` for adaption 3/4 networking.
- Global `gsm_mux[MAX_MUX]` maps tty minors to active muxes; `gsm_register_devices()` exposes DLCIs 1..63 per mux as real tty devices.

Risks and study notes:
- Lifetime and locking are the hard part: `gsm_mux_lock`, `gsm->mutex`, `tx_lock`, `control_lock`, each `dlci->lock`, plus work/timer callbacks and tty callbacks. The file itself still carries TODOs about locking/refcounts/lifetime cleanup.
- State transitions are distributed across timers, inbound frames, and ioctl/open paths; focus on `gsm_dlci_begin_open/close()`, `gsm_dlci_t1()`, `gsm_queue()`, and `gsm_control_*()`.
- Flow control exists at multiple layers: tty XON/XOFF, DLCI modem bits, control-channel `FCOFF/FCON`, and per-DLCI `constipated/throttled`.
- Network mode mutates a DLCI’s adaption/data callback in place (`gsm_create_network()`), so tty/network role switching is stateful and easy to misuse.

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

## `sources/bpf-next/drivers/tty/n_null.c`
Minimal fallback line discipline `N_NULL`. It exists so the tty layer has a “do nothing / unsupported” discipline for failure paths.

Important symbols and configuration:
- Only two operations are implemented: `n_null_read()` and `n_null_write()`, both returning `-EOPNOTSUPP`.
- `null_ldisc` registers as `.num = N_NULL`, `.name = "n_null"`.

Dependencies and integration role:
- Depends only on basic tty/module infrastructure.
- No open/close/poll/ioctl/receive path is supplied; it is intentionally inert.

Risks and study notes:
- `n_null_init()` uses `BUG_ON(tty_register_ldisc(&null_ldisc))`, so registration failure is treated as fatal rather than recoverable.
- This file is mostly useful as a control/baseline when comparing richer line disciplines.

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

## `sources/bpf-next/drivers/tty/nozomi.c`
PCI tty driver for Option “Nozomi” HSDPA cards. It exposes several tty ports backed by shared-memory mailboxes and interrupt-driven flow control rather than a line discipline.

Important symbols and configuration:
- `struct nozomi` is per-card state: MMIO base/registers, parsed card config table, interrupt mask (`last_ier`), shared send buffer, per-port state, and open-tty count.
- `struct port` wraps one logical channel: `tty_port`, modem control state (`ctrl_ul` / `ctrl_dl`), uplink fifo, MMIO addresses/sizes for A/B buffers, toggle bits, and waitqueue/stat counters.
- `struct config_table` and `struct toggles` describe the on-card mailbox layout; there are separate big-endian/little-endian layouts.
- Interrupt tokens (`MDM_*`, `DIAG_*`, `APP*_*`, `CTRL_*`, `RESET`) and toggle handling drive all transport logic.

Dependencies and integration role:
- Integrates as a PCI driver plus a dynamic tty driver (`name = "noz"`). Probe allocates per-port tty devices; remove tears them down.
- Uses MMIO reads/writes (`readw/readl`, `writew/writel`) to card memory, kfifo for uplink buffering, tty flip buffers for downlink delivery, and sysfs attributes (`card_type`, `open_ttys`) for simple observability.
- `interrupt_handler()` is the protocol engine: reset/init handshake, flow-control exchange, receive path, transmit completion, and per-port flip pushing.

Risks and study notes:
- Toggle synchronization is fragile by design: `handle_data_dl()` / `handle_data_ul()` treat unexpected A/B ordering as “out of sync” and log errors.
- Flow control and tty throttling are tightly coupled; `receive_data()` disables downlink interrupts if the tty is throttled, and `ntty_unthrottle()` must re-enable them.
- Device teardown has an explicit race comment in `tty_exit()` and uses a polling loop on `open_ttys`, which is a weak shutdown strategy.
- Start with `nozomi_read_config_table()`, `nozomi_setup_memory()`, and `interrupt_handler()`; those explain the hardware/software contract better than the tty methods alone.
