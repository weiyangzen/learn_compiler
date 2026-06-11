# Research: sources/bpf-next/drivers/gpu/drm/drm_file.c

Source group: `group-001631-23fabd411282`
Grouped report: `Docs/researches/groups/group-001631-23fabd411282_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_file.c`
- Purpose: DRM core file-descriptor lifecycle and event delivery implementation, including open/release paths, per-file state allocation, async event queues, fdinfo reporting, and anonymous/mock DRM files.
- Important symbols:
  - Open/close: `drm_open()`, `drm_open_helper()`, `drm_release()`, `drm_release_noglobal()`, `drm_close_helper()`.
  - Per-file state: `drm_file_alloc()`, `drm_file_free()`, `drm_file_update_pid()`.
  - Event path: `drm_read()`, `drm_poll()`, `drm_event_reserve_init*()`, `drm_event_cancel_free()`, `drm_send_event*()`.
  - Stats/fdinfo: `drm_show_memory_stats()`, `drm_show_fdinfo()`, `drm_fdinfo_print_size()`, `drm_print_memory_stats()`.
  - Test/internal helper: `mock_drm_getfile()`.
- Dependencies: DRM GEM/syncobj/prime subsystems, debugfs client accounting, anon inodes, RCU/pid tracking, DMA fences, poll/waitqueues, optional old-driver global mutex behavior.
- Integration role: every DRM driver’s `file_operations` typically enters here for `open`, `release`, `read`, and `poll`; event-producing KMS and render paths rely on this queueing model.
- Risks:
  - Legacy `drm_global_mutex` remains for drivers with deprecated `load/unload`, so behavior differs by driver capabilities.
  - Event buffering is bounded by `file_priv->event_space`; producers must reserve correctly or userspace can starve on oversized/unread events.
  - `drm_read()` has a careful unlock/sleep/relock loop; correctness depends on event list and `event_space` accounting staying paired.
- Study notes: this file is a key ABI boundary. `drm_show_memory_stats()` uses GEM object callbacks (`rss`, `status`) when available, so fdinfo accuracy varies by driver implementation.
