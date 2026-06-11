# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/server.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/server.py`
- Purpose: the core DAP runtime: request registry, capability registry, threading, cancellation, event deferral, request dispatch, and server lifecycle.
- Important symbols/config: `request` and `capability` decorators register handlers and wrap them for thread affinity and stopped-state checks; `DeferredRequest` supports delayed replies; `CancellationHandler` tracks in-flight/deferred requests and uses `gdb.interrupt()` for gdb-thread cancellation; `send_gdb`/`send_gdb_with_response` bridge to the GDB thread.
- Dependencies/integration/risks: depends on `.io`, `.startup`, `gdb.post_event`, and broad cross-module globals like `events.inferior_running`; this is the main concurrency-critical module, with multiple shared-state locks, deferred-event queues, cancellation heap behavior, and client line/column numbering state all concentrated here.
