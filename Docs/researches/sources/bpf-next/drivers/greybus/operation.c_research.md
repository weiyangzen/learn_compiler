# Research: sources/bpf-next/drivers/greybus/operation.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/operation.c`
- Purpose: transport-independent Greybus RPC engine: message allocation, operation lifecycle, sync/async request handling, timeouts, response matching, and cancellation.
- Important symbols/config: slab caches `gb_operation_cache`/`gb_message_cache`; completion workqueue `gb_operation_completion_wq`; result state machine using `-EBADR` and `-EINPROGRESS`; `gb_operation_create_*()`, `gb_operation_request_send()`, `gb_connection_recv()`, `greybus_message_sent()`, cancellation helpers.
- Dependencies: host-driver callbacks (`message_send`, `message_cancel`), connection state/locks, timers, workqueues, tracepoints.
- Integration role: core messaging layer used by SVC and protocol drivers regardless of underlying transport.
- Risks: correctness depends on transport drivers always calling `greybus_message_sent()`; result-setting is concurrency-sensitive and intentionally “first final result wins”; cancellation waits on `operation->active` transitions and assumes transports honor `message_cancel`; short-response acceptance depends on external policy via `gb_operation_short_response_allowed()`.
- Study notes: incoming messages are copied in atomic context into operation-owned buffers, then processed on workqueues; outgoing operations store both request and preallocated response buffers, with timeout-driven completion routed through the global completion workqueue.
