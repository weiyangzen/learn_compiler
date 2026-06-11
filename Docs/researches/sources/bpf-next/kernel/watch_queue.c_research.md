# Research: sources/bpf-next/kernel/watch_queue.c

Source group: `group-003954-b6ff2d998d83`
Grouped report: `Docs/researches/groups/group-003954-b6ff2d998d83_research.md`

## `sources/bpf-next/kernel/watch_queue.c`
- Purpose: implements the kernel watch queue transport on top of pipes. It manages preallocated notification storage, queue-local filtering, watch attachment/removal, and delivery of `struct watch_notification` records to user-visible pipe buffers.
- Important symbols/configuration:
  - `WATCH_QUEUE_NOTE_SIZE` and `WATCH_QUEUE_NOTES_PER_PAGE` define fixed-size notification slots backed by pages.
  - `lock_wqueue()` / `unlock_wqueue()` gate access to `wqueue->pipe`; comments make the RCU read lock a required precondition.
  - `watch_queue_pipe_buf_release()` returns a consumed slot to `wqueue->notes_bitmap`; it reconstructs the slot index from `pipe_buffer` offset/length and `page->private`.
  - `post_one_notification()` is the core enqueue path: checks ring fullness, finds a free note bit, copies the notification into a page slot, publishes a `pipe_buffer`, marks loss with `PIPE_BUF_FLAG_LOSS` on overflow, and wakes readers / async listeners.
  - `filter_watch_notification()` applies per-type and per-subtype/info filters from `struct watch_filter`.
  - `watch_queue_set_size()` allocates ring capacity, charges pipe buffers to the user, allocates per-page note storage plus bitmap state, and records the true accounted size in `pipe->nr_accounted`.
  - `watch_queue_set_filter()` copies a userspace filter, validates masks, ignores unknown watch types, builds internal `struct watch_filter`, and swaps it with `rcu_replace_pointer()`.
  - Lifecycle helpers: `put_watch_queue()`, `put_watch()`, `watch_queue_clear()`, `watch_queue_init()`, `get_watch_queue()`.
  - Object integration helpers: `init_watch()`, `add_watch_to_object()`, `remove_watch_from_object()`, and exported `__post_watch_notification()`.
- Dependencies/integration role:
  - Depends on pipe internals (`struct pipe_inode_info`, `pipe_buf`, `pipe_resize_ring`, `wake_up_interruptible_sync_poll_locked`), RCU, krefs, page allocation/mapping, credentials, and LSM hook `security_post_notification()`.
  - This file is the generic hub between watched kernel objects (`struct watch_list`) and the userspace-consumable pipe transport.
- Risks:
  - Concurrency is subtle: many functions require both RCU protection and queue/list locks in a specific order; misuse would create UAF or deadlock bugs.
  - Overflow handling only marks loss on the previous buffer slot; consumers must understand `PIPE_BUF_FLAG_LOSS`.
  - `watch_queue_set_size()` has a hard `nr_notes <= 512` limit marked `TODO`, so scaling policy is intentionally provisional.
  - Filter import accepts unknown types by dropping them silently, which is compatibility-friendly but easy to misread during debugging.
- Study notes:
  - Track the ownership model carefully: `watch_list` owns one ref, `wqueue->watches` owns another, and removals transfer ownership between structures before `put_watch()`.
  - The notification data path is page-slot based, not dynamically allocated per event; bitmap recycling via `watch_queue_pipe_buf_release()` is essential to understanding capacity.
