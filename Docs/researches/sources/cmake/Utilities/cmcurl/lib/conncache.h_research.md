# Research: sources/cmake/Utilities/cmcurl/lib/conncache.h

## Purpose
Declares the connection-pool data structure and public APIs for adding, finding, pruning, terminating, and iterating pooled connections.

## Important APIs/Data Structures
- `struct cpool` defines the pool state: destination bundle hash, connection counters, ID generators, cleanup timestamp, internal maintenance handle, optional share owner, and lock/init flags.
- `Curl_conn_terminate()` is the lifecycle-critical API for taking ownership of a connection and closing or gracefully shutting it down.
- Initialization and teardown: `Curl_cpool_init()` and `Curl_cpool_destroy()`.
- Reuse management: `Curl_cpool_add()`, `Curl_cpool_check_limits()`, `Curl_cpool_find()`, `Curl_cpool_conn_now_idle()`, `Curl_cpool_prune_dead()`, `Curl_cpool_upkeep()`, and `Curl_cpool_nw_changed()`.
- ID-oriented helpers: `Curl_cpool_xfer_init()`, `Curl_cpool_get_conn()`, `Curl_cpool_do_by_id()`, and `Curl_cpool_do_locked()`.
- Callback typedefs `Curl_cpool_conn_match_cb`, `Curl_cpool_done_match_cb`, and `Curl_cpool_conn_do_cb` define extension points for pool iteration under lock.

## Control Flow
- The header itself contains no implementation logic.
- It defines how callers interact with pooled connections: initialize a transfer’s pool identity, search bundles by destination, mark connections idle, periodically prune dead entries, and terminate or inspect connections by ID.
- The callback comments document an important control-flow rule: some callbacks run while the pool lock is held.

## Dependencies
- Includes `curlx/timeval.h`.
- Forward-declares connection, easy, multi, poll, waitfd, and share types to keep the interface lightweight.

## Integration Points
- Used by `connect.c`, `cfilters.c`, transfer code, multi code, and shared-handle code whenever connection reuse or shutdown coordination is needed.
- Provides the abstraction that lets higher layers avoid manipulating bundle/hash internals directly.

## Risks
- The lock-held callback contract is easy to misuse; callbacks must avoid unsafe reentry or expensive work.
- The API explicitly transfers ownership in `Curl_conn_terminate()`, so double-termination or post-terminate use would be severe bugs.
- The separation between pool ownership by easy, multi, or share handles means callers must use the correct active context.

## Test/Build Signals
- Since the interface is broad and stateful, successful integration depends on many callers compiling against the same ownership and locking expectations.
- The comments about shutdown and detached connections are strong invariants that should be covered by integration tests even though the header has no direct test hooks.
