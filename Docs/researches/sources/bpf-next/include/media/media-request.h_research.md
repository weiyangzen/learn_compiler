# Research: sources/bpf-next/include/media/media-request.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/media-request.h`
Purpose: media request API for batching stateful operations across buffers and controls. It defines request state machine enums, `struct media_request`, request-object ops/state, locking helpers for access/update, bind/unbind/complete flows, and config-dependent stubs.  
Dependencies/integration: sits atop `media_device`, krefs, spinlocks, wait queues, and per-driver request object types. Risk/study note: request correctness depends on state transitions and completion accounting (`num_incomplete_objects`, manual completion), so double-complete or forgotten unbinds can stall requests indefinitely.
