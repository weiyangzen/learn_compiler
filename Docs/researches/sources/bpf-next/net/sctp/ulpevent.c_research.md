# Research: sources/bpf-next/net/sctp/ulpevent.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/ulpevent.c`
Purpose: construction, ownership/accounting, metadata export, and destruction of SCTP ULP events for both notifications and received data.

Important symbols/configuration: event constructors such as `sctp_ulpevent_make_assoc_change()`, `_make_peer_addr_change()`, `_make_remote_error()`, `_make_send_failed[_event]()`, `_make_shutdown_event()`, `_make_adaptation_indication()`, `_make_rcvmsg()`, `_make_pdapi()`, `_make_authkey()`, `_make_sender_dry_event()`, `_make_stream_reset_event()`, `_make_assoc_reset_event()`, `_make_stream_change_event()`. Readout helpers include `read_sndrcvinfo()`, `read_rcvinfo()`, `read_nxtinfo()`.

Dependencies: SKB ownership/accounting, association refcounting, TSN marking via `sctp_tsnmap_mark()`, receive-window accounting, chunk references, and socket cmsg APIs.

Integration role: the common representation passed from SCTP internals into socket receive queues and notifications. It bridges wire chunks and user-space observable ancillary data/notifications.

Risks: data events clone or expand SKBs and recursively account for fragment lists; incorrect ownership handling would leak association refs or rwnd. `sctp_ulpevent_make_rcvmsg()` marks TSNs only after memory allocation succeeds, so receive/drop behavior depends on this ordering. Several notification constructors trim or pull protocol headers from copied SKBs, so length calculations are delicate.

Study notes: ownership is centralized in `sctp_ulpevent_set_owner()/release_owner()`; data vs notification teardown diverges in `sctp_ulpevent_free()`. `sctp_ulpevent_make_rcvmsg()` is the key entry point for normal data.
