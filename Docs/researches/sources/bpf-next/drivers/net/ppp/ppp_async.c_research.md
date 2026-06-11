# Research: sources/bpf-next/drivers/net/ppp/ppp_async.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_async.c`
Purpose: PPP line discipline and channel driver for asynchronous serial TTYs. It performs PPP octet-stuffing, FCS handling, ACCM processing, and bridges between TTY callbacks and generic PPP channels.

Important symbols/configuration:
- `struct asyncppp` stores TTY binding, ACCM state, TX/RX locks, in-progress TX packet encoding state, receive packet assembly, tasklet, and `struct ppp_channel`.
- `ppp_ldisc` registers line discipline `N_PPP`.
- `ppp_async_encode()` performs async framing: flag insertion, optional A/C and protocol compression, escaping, FCS trailer.
- `ppp_async_input()` and `process_input_packet()` implement receive parsing, de-escaping, FCS verification, and packet queueing.
- `async_lcp_peek()` inspects LCP Configure-Request/Ack to update MRU and async maps early.

Dependencies:
- TTY line-discipline APIs and driver `write`/`write_wakeup`.
- Generic PPP exports: `ppp_register_channel`, `ppp_input`, `ppp_input_error`, `ppp_output_wakeup`.
- CRC-CCITT/FCS helpers and PPP ioctl definitions.

Integration role:
- `ppp_asynctty_open()` registers a PPP channel, then TTY RX/TX events are converted into PPP channel traffic.
- The tasklet `ppp_async_process()` is the handoff point to generic PPP and also triggers deferred transmit wakeups.

Risks:
- Concurrency is split across global `disc_data_lock`, per-instance spinlocks, tasklet context, and TTY callbacks.
- `XMIT_BUSY`/`XMIT_WAKEUP` logic is recursion-avoidance for pathological tty/pty setups; easy to regress.
- Receive path mixes error flags, ACCM skipping, escape state, and incremental skb growth; malformed input handling is subtle.

Study notes:
- Read lifecycle in order: `ppp_asynctty_open` -> TTY callbacks -> `ppp_async_process`.
- `async_lcp_peek()` is important because negotiated options affect framing before userland reacts.
- `SC_RCV_BITS` tracking is a side-channel for line quality / 8-bit cleanliness detection, not core framing.
