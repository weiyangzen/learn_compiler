# Research: sources/bpf-next/include/linux/rolling_buffer.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rolling_buffer.h`
Purpose: API for a producer/consumer rolling buffer built from folio queues, with an `iov_iter` tracking unread data and snapshot support. Important symbols: `struct rolling_buffer`, `struct rolling_buffer_snapshot`, mark bits `ROLLBUF_MARK_1/2`, and functions `rolling_buffer_init/make_space/load_from_ra/append/delete_spent/clear`.
Dependencies/integration: depends on `folio_queue`, `iov_iter`, readahead, and folio batches, so it sits in buffered I/O or cache-streaming code paths. Risks/study notes: comments state the buffer must never be empty, which is a key invariant for concurrent head/tail updates; snapshot semantics deserve attention if readers race with producers.
