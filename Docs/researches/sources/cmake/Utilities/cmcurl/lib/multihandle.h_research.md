# Research: sources/cmake/Utilities/cmcurl/lib/multihandle.h

## Purpose
Defines curl's internal multi-handle data model: the scheduler state machine enum, completion-message wrapper, and the full `struct Curl_multi` layout used by `multi.c`, `multi_ev.c`, and `multi_ntfy.c`.

## Important APIs/Data Structures
- `struct Curl_message`: wraps the public `CURLMsg` with a linked-list node so completed transfers can be queued in `msglist`.
- `typedef enum CURLMstate`: internal transfer lifecycle states from `MSTATE_INIT` through `MSTATE_MSGSENT`.
- `struct Curl_multi`: contains transfer tables/bitsets, admin easy handle, callback pointers, DNS/TLS caches, timer tree, event and notification subsystems, connection pool/shutdown managers, wakeup sockets, concurrency limits, and reentrancy/death flags.
- Macros: `CURLPIPE_ANY`, `ENABLE_WAKEUP`, and `INITIAL_MAX_CONCURRENT_STREAMS`.

## Control Flow
- The header itself has no runtime logic, but its data layout drives the entire state machine and event loop implemented in `multi.c`.
- `CURLMstate` values are consumed by `multi.c`'s `multistate()` and `multi_runsingle()` switch.

## Dependencies
- Pulls in linked-list, hash, connection-cache, DNS-cache, PSL, socketpair, bitset, and table headers because the struct embeds those types directly.
- Forward declares `struct connectdata` and `struct Curl_easy`.
- Includes `multi_ev.h` and `multi_ntfy.h`, binding the event and notification subsystems into the multi-handle definition.

## Integration Points
- `multi.c` constructs, mutates, and destroys this struct.
- `multi_ev.c` and `multi_ntfy.c` access embedded `ev`, `ntfy`, callback pointers, and guard flags.
- Protocol handlers indirectly rely on fields such as `multiplexing`, timer callbacks, and shared transfer buffers through APIs declared in `multiif.h`.

## Risks
- This is a high-coupling header: field ordering and presence are assumed by multiple internal modules.
- The comment requiring `curl_trc.c` state-name updates when `CURLMstate` changes is a maintenance trap; enum changes need synchronized trace support.
- Several BIT flags (`dead`, `in_callback`, borrowed-buffer flags) encode critical invariants that are easy to violate if new code bypasses the existing helpers.

## Test/Build Signals
- `ENABLE_WAKEUP` is platform-conditional and changes the struct layout by adding `wakeup_pair`.
- `USE_WINSOCK`, `USE_RESOLV_THREADED`, `USE_LIBPSL`, `USE_OPENSSL`, and `DEBUGBUILD` all conditionally add fields.
- No local tests exist, so structural correctness relies on compile-time synchronization with the implementation files.
