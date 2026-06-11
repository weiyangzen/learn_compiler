# Research: sources/bpf-next/net/rxrpc/call_state.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/call_state.c`
Tiny but important state-transition helpers for calls. `rxrpc_set_call_completion()` is the lockless completion primitive, ordering `abort_code/error/completion` before publishing `RXRPC_CALL_COMPLETE`; `rxrpc_call_completed()`, `rxrpc_abort_call()`, and `rxrpc_prefail_call()` are the main wrappers. Integration role is correctness glue for recvmsg, socket notification, and destroy paths; study note: `rxrpc_prefail_call()` writes `_state` directly and sets `RELEASED` without the release-store helper, which looks intentional for never-published calls but should be treated as a special-case path.
