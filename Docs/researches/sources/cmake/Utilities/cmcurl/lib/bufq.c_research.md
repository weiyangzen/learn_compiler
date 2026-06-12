# Research: sources/cmake/Utilities/cmcurl/lib/bufq.c

## Purpose
This file implements `bufq`, curl's reusable chunked byte-queue abstraction. It supports buffered reads, writes, peeking, skipping, reader/writer callback adaptation, and optional spare-chunk pooling.

## Important APIs/Data Structures
- Core structures come from `bufq.h`: `buf_chunk`, `bufc_pool`, and `bufq`.
- Pool APIs: `Curl_bufcp_init`, `Curl_bufcp_free`.
- Queue APIs: initialization variants, `Curl_bufq_write`, `Curl_bufq_read`, `Curl_bufq_peek`, `Curl_bufq_skip`, `Curl_bufq_pass`, `Curl_bufq_slurp`, `Curl_bufq_sipn`, and `Curl_bufq_write_pass`.
- Internal helpers include chunk-level read/write/peek routines, `get_spare`, `get_non_full_tail`, and `prune_head`.

## Control Flow
The queue stores data across a linked list of fixed-size chunks. Writes request a tail chunk, allocate or reuse spare storage if needed, append until full or input exhaustion, and return `CURLE_AGAIN` only when no bytes could be accepted because the queue is full. Reads pull from the head chunk, prune fully consumed chunks, and either recycle or free them depending on options and pool usage. Higher-level pass/slurp helpers bridge queue data to callback-based writers and readers, handling partial progress and `CURLE_AGAIN` semantics carefully so callers can use the queue in nonblocking I/O paths.

## Dependencies
- Uses only `curl_setup.h` and standard curl allocation/macros through the header.
- Designed to be shared by higher-level protocol filters like the HTTP/2 proxy tunnel.

## Integration Points
- Serves as the buffering primitive for network ingress/egress and protocol tunnel payload queues.
- Optional `bufc_pool` sharing lets multiple queues reuse chunk allocations in a single-threaded subsystem.
- `Curl_bufq_write_pass` is particularly useful for staged sending: write directly when possible, fall back to buffering when blocked.

## Risks
- `BUFQ_OPT_SOFT_LIMIT` means a queue can grow beyond `max_chunks`; callers must treat `is_full` as a pressure signal, not a hard bound.
- The pool is explicitly not thread-safe.
- Error returns can occur after partial mutation, so callers need to respect the returned byte counts and not assume rollback semantics.
- Allocation size uses `sizeof(*chunk) + chunk_size`, so correctness depends on the flexible tail storage convention used by `buf_chunk`.

## Test/Build Signals
- Frequent `DEBUGASSERT` checks show the implementation relies on internal invariants such as nondecreasing offsets and valid chunk counts.
- Separate read/write/pass/slurp APIs indicate this module is meant to support both pull- and push-style nonblocking transport tests.
