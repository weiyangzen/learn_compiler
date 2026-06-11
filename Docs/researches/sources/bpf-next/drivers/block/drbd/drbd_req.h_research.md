# Research: sources/bpf-next/drivers/block/drbd/drbd_req.h

Source group: `group-001063-e06a754914e9`
Grouped report: `Docs/researches/groups/group-001063-e06a754914e9_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_req.h`
- Purpose: declares the primary request state machine interface and bit encodings shared across DRBD request processing. It documents the intended lifecycle of `struct drbd_request` and provides the public helpers used by other modules.
- Important symbols/configuration: `enum drbd_req_event` enumerates all request lifecycle events, including queueing, send/ack outcomes, local completion errors, suspend/resend flows, and synthetic barrier handling. `enum drbd_req_state_bits` defines the packed bit layout for local state, network state, operation type (`RQ_WRITE`, `RQ_UNMAP`, `RQ_ZEROES`), activity-log status, unplug hinting, postponement, and expected ACK classes.
- Public API: exports `start_new_tl_epoch()`, `drbd_req_destroy()`, `__req_mod()`, `complete_master_bio()`, `request_timer_fn()`, `tl_restart()`, `_tl_restart()`, `tl_abort_disk_io()`, `drbd_restart_request()`, and `drbd_should_do_remote()`. Inline wrappers `_req_mod()` and `req_mod()` provide unlocked/locked event application with deferred bio completion outside the spinlock.
- Integration role: this header is the contract between request producers/consumers. `drbd_req.c` implements the state machine; `drbd_receiver.c` and likely sender/endio paths use the exported events and bit flags to move requests through network/local completion.
- Risks: correctness depends on callers honoring lock context and event semantics. The bitfield packs many orthogonal concerns into a single `rq_state`; misuse of flags like `RQ_NET_PENDING`, `RQ_NET_DONE`, `RQ_COMPLETION_SUSP`, or expected-ACK bits can create leaks, premature completion, or bitmap corruption.
- Study notes: the comments above `enum drbd_req_state_bits` are high-value; they describe the intended state encodings more clearly than the implementation alone. When reading `drbd_req.c`, keep this header open to translate transition sets/clears into lifecycle meaning.
