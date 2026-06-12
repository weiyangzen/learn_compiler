# Research: sources/cmake/Utilities/cmcurl/lib/conncache.c

## Purpose
Implements cmcurl’s connection pool (`cpool`) and connection termination logic. It groups reusable connections by destination, enforces per-destination and global limits, prunes dead or stale connections, and routes discarded connections into graceful shutdown handling when possible.

## Important APIs/Data Structures
- `struct cpool_bundle` stores all pooled connections for one destination string in a linked list.
- `struct cpool` itself is declared in the header and managed here with hash-table storage `dest2bundle`, counters, ID allocators, timestamps, and optional share ownership.
- Locking macros `CPOOL_LOCK` / `CPOOL_UNLOCK` coordinate access and integrate with shared-handle locking.
- Public APIs include `Curl_cpool_init()`, `Curl_cpool_destroy()`, `Curl_cpool_xfer_init()`, `Curl_cpool_add()`, `Curl_cpool_find()`, `Curl_cpool_conn_now_idle()`, `Curl_cpool_prune_dead()`, `Curl_cpool_upkeep()`, `Curl_cpool_get_conn()`, `Curl_cpool_do_by_id()`, `Curl_cpool_do_locked()`, `Curl_cpool_nw_changed()`, and `Curl_conn_terminate()`.
- Internal helpers such as `cpool_get_oldest_idle()`, `cpool_foreach()`, and `cpool_discard_conn()` implement limit enforcement and teardown policy.

## Control Flow
- `Curl_cpool_init()` initializes the destination-to-bundle hash and records the internal maintenance handle.
- `Curl_cpool_add()` creates or finds a destination bundle, appends the connection, assigns a monotonically increasing `connection_id`, and updates counts.
- `Curl_cpool_check_limits()` enforces per-destination and total connection limits by preferentially closing pending shutdown entries or oldest idle pooled connections until space is available.
- `Curl_cpool_conn_now_idle()` updates `lastused` and may evict the oldest idle connection if the multi handle’s maxconnects budget is exceeded.
- `Curl_conn_terminate()` removes a connection from the pool if present, decides whether the connection is treated as aborted, and then either hands it to multi shutdown management or terminates it immediately.
- `Curl_cpool_prune_dead()` periodically scans at most once per second and reaps no-reuse or dead-looking connections.
- `Curl_cpool_nw_changed()` marks all pooled connections stale and then removes idle no-reuse ones to avoid reusing paths after network changes.

## Dependencies
- Uses `conncache.h` for the public pool structure and API declarations.
- Integrates tightly with `cshutdn.h`, `multiif.h`, `multihandle.h`, and `curl_share.h` for shutdown management and shared-pool locking.
- Depends on connection llist/hash utilities from core curl infrastructure and timing helpers from progress/time modules.
- Uses `sigpipe.h` during pool destruction to safely terminate many connections.

## Integration Points
- Multi handles, easy handles, and share handles can each own or reference a pool instance through `cpool_get_instance()`.
- Connection setup and transfer code rely on IDs assigned here for `Curl_getconnectinfo()` and related lookup paths.
- Shutdown management is delegated to `Curl_cshutdn_*` helpers rather than performed inline when a multi handle is available.
- Limit enforcement affects connection reuse decisions globally, not just per transfer.

## Risks
- Pool operations may run under user callbacks or share locks; reentrancy and lock-order mistakes would be high-impact.
- Connection IDs and easy IDs are incrementing counters; wraparound is handled only minimally and could complicate long-lived-process debugging.
- Eviction policy is based on oldest idle time and shutdown counts; if a protocol forgets to update idle state correctly, reuse and pruning decisions degrade.
- `Curl_conn_terminate()` assumes the caller detached `data->conn`; misuse would break invariants around active transfers and pool mutation.

## Test/Build Signals
- There are no direct `UNITTEST` tags in this file, but trace messages around add/evict/shutdown are useful runtime signals.
- Build correctness depends on hash/list/share/shutdown support compiling together.
- Good integration tests would cover shared pools, destination and total limit enforcement, dead-connection pruning, connect-only termination, and network-change invalidation.
