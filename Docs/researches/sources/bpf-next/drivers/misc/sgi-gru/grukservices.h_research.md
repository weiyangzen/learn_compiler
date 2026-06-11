# Research: sources/bpf-next/drivers/misc/sgi-gru/grukservices.h

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grukservices.h`
- Purpose: public kernel header for GRU kernel services, especially message queues, GPA read/copy, and async resource reservation APIs.
- Important symbols/config: `struct gru_message_queue_desc`, `gru_create_message_queue()`, `gru_send_message_gpa()`, `gru_get_next_message()`, `gru_free_message()`, `gru_read_gpa()`, `gru_copy_gpa()`, async reservation/lock/wait functions, and message send status codes `MQE_*`.
- Dependencies: assumes `struct completion` and GRU constants/types are available through including code paths; API is intentionally thin and opaque about internal queue layout.
- Integration role: shared contract between GRU implementation and clients such as UV/XP code using GRU-backed transport or remote-memory reads/copies.
- Risks: ABI is C-struct based, so field layout of `gru_message_queue_desc` matters to in-tree callers; comments note missing policy knobs and interrupt-vector plumbing limitations.
- Study notes: message payloads reserve the first 32 bits for GRU transport metadata, so callers must not treat the first word as application-owned.
