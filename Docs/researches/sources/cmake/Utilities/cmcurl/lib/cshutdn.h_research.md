# Research: sources/cmake/Utilities/cmcurl/lib/cshutdn.h
## Purpose
Declares the connection-shutdown manager used by curl multi handles. It defines the small public interface for enqueuing connections for graceful shutdown and integrating those shutdowns with waiting/polling code.

## Important APIs/Data Structures
The main data structure is `struct cshutdn`, which owns a linked list of shutdown-pending connections, a pointer to its owning `Curl_multi`, and an `initialised` bit. Exported functions cover single-step shutdown, immediate termination, list initialization/destruction, counting, destination-based eviction, and waitfd/pollfd/fd_set population.

## Control Flow
Runtime flow is externalized through function calls rather than inline logic. Callers initialize the manager with a multi handle, add connections as they leave the pool, periodically call `Curl_cshutdn_perform()`, and finally destroy the manager to finish or force-close leftovers.

## Dependencies
The header uses forward declarations for `connectdata`, `Curl_easy`, `curl_pollfds`, `Curl_waitfds`, `Curl_multi`, `Curl_share`, and `Curl_sigpipe_ctx`. It assumes `Curl_llist` and `BIT()` are available from broader curl headers included before or alongside it.

## Integration Points
This interface is consumed by connection-pool and multi-loop code. The pollfd/setfd helpers make it usable across curl's different waiting backends without exposing internal shutdown iteration details.

## Risks
The API transfers ownership in some calls, notably `Curl_cshutdn_terminate()`, so misuse can cause double-free or dangling connection references. Because the header exposes counting and eviction helpers, external code can influence shutdown fairness and graceful-vs-forced tradeoffs.

## Test/Build Signals
The header itself is unguarded by feature macros, implying the shutdown manager is expected in general builds that include the relevant transport machinery. Its rich API surface suggests integration tests around count accuracy, destination filtering, and fd propagation rather than unit-style header tests.
