# Research: sources/cmake/Utilities/cmcurl/lib/bufq.h

## Purpose
This header declares curl's buffered queue abstraction and documents its operational model, limits, and option flags.

## Important APIs/Data Structures
- `struct buf_chunk` is a fixed-capacity storage node with read and write offsets.
- `struct bufc_pool` manages spare chunks shared across queues in one thread.
- `struct bufq` tracks active head/tail chunks, spare storage, pool usage, limits, and option flags.
- Option flags are `BUFQ_OPT_NONE`, `BUFQ_OPT_SOFT_LIMIT`, and `BUFQ_OPT_NO_SPARES`.
- APIs cover initialization, lifecycle, byte I/O, peeking, skipping, reader/writer adaptation, and mixed buffer/direct-send behavior.

## Control Flow
The header mostly specifies behavior rather than executing it. The inline contract matters: full queues usually return `CURLE_AGAIN`, soft-limit mode allows overcommit while still reporting fullness, and spare chunk retention depends on whether a pool is attached or `BUFQ_OPT_NO_SPARES` is set.

## Dependencies
- Includes `curl_setup.h`.
- Exposes callback typedefs `Curl_bufq_writer` and `Curl_bufq_reader` that higher layers must implement.

## Integration Points
- Used by transport and protocol code that needs bounded buffering without pulling in a more complex container.
- The pool-sharing API is an integration hook for subsystems that maintain many similarly sized queues.
- The callback-based APIs make `bufq` fit naturally between socket send/recv functions and protocol parsers.

## Risks
- The contracts distinguish "no progress because blocked" from "real error" through both `CURLcode` and byte counters; callers must obey both.
- The queue is documented as single-threaded when sharing pools, so misuse under concurrency would be subtle.
- Because `full` does not always mean "cannot grow" in soft-limit mode, callers need to read the option semantics closely.

## Test/Build Signals
- The detailed comments around blocking, partial progress, and spare-chunk policy are strong indicators that these semantics are important for upper-layer nonblocking tests.
- Fixed chunk sizing and explicit max-chunk limits make the component straightforward to stress with deterministic memory-bound test cases.
