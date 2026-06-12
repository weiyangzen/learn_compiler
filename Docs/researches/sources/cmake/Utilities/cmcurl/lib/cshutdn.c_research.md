# Research: sources/cmake/Utilities/cmcurl/lib/cshutdn.c
## Purpose
Implements deferred, mostly non-blocking connection shutdown management for multi handles. Instead of always tearing down connections synchronously, it tracks shutdown work on a per-connection list and integrates that work with poll/select/event-loop processing.

## Important APIs/Data Structures
Major entry points are `Curl_cshutdn_run_once()`, `Curl_cshutdn_terminate()`, `Curl_cshutdn_init()`, `Curl_cshutdn_destroy()`, `Curl_cshutdn_add()`, `Curl_cshutdn_perform()`, and the poll/setfd helpers. Internally, the `struct cshutdn` list stores `connectdata` nodes pending shutdown, while helpers such as `cshutdn_run_conn_handler()`, `cshutdn_perform()`, `cshutdn_wait()`, and `cshutdn_terminate_all()` coordinate protocol disconnect callbacks and socket shutdown progress.

## Control Flow
Shutdown begins by attaching an easy handle to a connection, running any protocol-specific disconnect hook once, then attempting socket-level shutdown on primary and secondary sockets. In multi mode, `Curl_cshutdn_add()` queues the connection, optional socket callbacks are refreshed, and later `Curl_cshutdn_perform()` advances each pending shutdown until completion or timeout. Final destruction drains the list with bounded waiting and force-closes anything left.

## Dependencies
This file depends on connection lifecycle helpers from `connect.h`, event and multi interfaces from `multiif.h`/`multi_ev.h`, progress timing, polling helpers, and signal suppression through `sigpipe.h`. It also relies on `urldata.h`/`url.h` for connection ownership semantics and admin-handle access.

## Integration Points
The module sits between protocol disconnect handlers, transport shutdown code, and the multi event loop. Its `add_pollfds`, `add_waitfds`, and `setfds` functions make pending shutdowns visible to whichever waiting primitive the caller is using, and `Curl_multi_connchanged()` is triggered after termination to notify the broader connection manager.

## Risks
The code has to temporarily attach a handle to a detached connection, so misuse can corrupt ownership assumptions. Some protocol shutdown handlers may block or mutate handle state, which is why the code prefers the multi admin handle and imposes short internal timeouts. Connection-limit enforcement can also discard the oldest shutting-down connection before it finishes gracefully.

## Test/Build Signals
The file contains explicit debug hooks: `CURL_GRACEFUL_SHUTDOWN` controls destroy-time timeout behavior, and trace messages document transitions. Good tests would cover socket-callback mode, shutdown-list counting, oldest-connection eviction, and forced cleanup after timeout.
